# Research: sources/linux/arch/m68k/kernel/vmlinux.lds.S

## Purpose
This is the top-level linker-script selector for m68k kernels. It chooses the appropriate full linker script for MMU, Sun-3, ColdFire, or no-MMU builds.

## Important APIs/data structures
It defines two `PT_LOAD` program headers (`text` and `data`) for MMU non-ColdFire builds and then includes one of `vmlinux-sun3.lds`, `vmlinux-std.lds`, or `vmlinux-nommu.lds`.

## Control flow
At preprocessing time, `CONFIG_MMU`, `CONFIG_COLDFIRE`, and `CONFIG_SUN3` decide which concrete linker script body becomes the kernel link description.

## Dependencies
It depends entirely on the included linker-script fragments and kernel config macros.

## Integration points
All early-boot code and linker-symbol consumers in setup/boot assembly depend on the final memory layout chosen here.

## Risks
Small conditional changes here can shift linker symbols, segment permissions, or load addresses for the whole kernel. The impact is global despite the file’s short size.

## Test/build signals
The direct signal is a successful final link with the expected program headers. Runtime validation is that boot-time linker symbols and segment layout match what `head.S` and setup code assume.
