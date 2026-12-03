vinios
======

a tiny x86 kernel, from nothing to text on screen.

```
  bios ─▶ grub ─▶ multiboot header ─▶ _start ─▶ kernel_main ─▶ vga 0xB8000
                   (boot.s)           stack     (kernel.c)     80x25 text
```

```
┌────────────────────────────────────────┐
│ bem vindo ao vini os!                  │
│                                        │
│                                        │
└────────────────────────────────────────┘
```


what's here
-----------

```
boot.s      multiboot header, 16k stack, jump to c, halt
kernel.c    vga text-mode driver (colors, putchar, write)
linker.ld   load at 2M, 4k-aligned sections
grub.cfg    boot entry
```

no libc, no os underneath. just freestanding c on i386.


build
-----

needs an `i686-elf` cross-compiler and grub.

```sh
i686-elf-as boot.s -o boot.o
i686-elf-gcc -c kernel.c -o kernel.o -std=gnu99 -ffreestanding -O2 -Wall -Wextra
i686-elf-gcc -T linker.ld -o vinios.bin -ffreestanding -O2 -nostdlib boot.o kernel.o -lgcc

mkdir -p isodir/boot/grub
cp vinios.bin isodir/boot/ && cp grub.cfg isodir/boot/grub/
grub-mkrescue -o vinios.iso isodir
```


run
---

```sh
qemu-system-i386 -cdrom vinios.iso
# or straight from the kernel binary
qemu-system-i386 -kernel vinios.bin
```


next
----

- [ ] newlines + scrolling
- [ ] gdt / idt
- [ ] keyboard interrupts
- [ ] paging
