# Research: sources/linux/arch/m68k/kernel/Makefile

## Purpose
Defines the object list for `arch/m68k/kernel` and gates optional low-level objects such as interrupt vectors, PCI support, DMA support, bootinfo procfs, U-Boot glue, kexec support, and early printk on the relevant config symbols.

## Important APIs/Data Structures
- Build entries: `obj-y	+= entry.o irq.o module.o process.o ptrace.o`; `obj-y	+= setup.o signal.o sys_m68k.o syscalltable.o time.o traps.o`; `obj-$(CONFIG_MMU_MOTOROLA) += ints.o vectors.o`; `obj-$(CONFIG_MMU_SUN3) += ints.o vectors.o`; `obj-$(CONFIG_PCI) += pcibios.o`; `obj-$(CONFIG_M68K_NONCOHERENT_DMA) += dma.o`

## Control Flow
The file has no runtime control flow. Its behavior is entirely kbuild-driven: `always-$(KBUILD_BUILTIN) += vmlinux.lds` forces the linker script artifact into built-in targets, unconditional `obj-y` lines add the core entry/IRQ/process/signal/syscall objects, and conditional `obj-$(CONFIG_...)` lines append feature- or platform-specific objects.

## Dependencies
- It depends on kbuild variables such as `KBUILD_BUILTIN` and config symbols including `CONFIG_MMU_MOTOROLA`, `CONFIG_SUN3`, `CONFIG_MMU_SUN3`, `CONFIG_PCI`, `CONFIG_M68K_NONCOHERENT_DMA`, `CONFIG_KEXEC_CORE`, `CONFIG_BOOTINFO_PROC`, `CONFIG_UBOOT`, and `CONFIG_EARLY_PRINTK`.
- The listed object files must exist elsewhere in `arch/m68k/kernel` or companion arch directories for the final link to succeed.

## Integration Points
It integrates with kbuild and determines which low-level arch objects and linker scripts reach the final kernel image.

## Risks
Mis-specified config conditionals can exclude essential low-level objects or pick the wrong linker script for an architecture variant. Because this is build plumbing, failures often surface late as missing symbols or malformed final images.

## Test/Build Signals
Primary signals are successful kbuild resolution of object lists, linker-script generation, and final kernel linkage for the relevant m68k defconfigs.
