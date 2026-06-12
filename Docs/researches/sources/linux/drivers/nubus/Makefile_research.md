# Research: sources/linux/drivers/nubus/Makefile

## Purpose
This Makefile builds the NuBus subsystem support files. It always includes core NuBus ROM scanning and bus support, and conditionally adds procfs support.

## Important APIs/data structures
The object list is `obj-y := nubus.o bus.o`, so the core scanner and bus implementation are built into the kernel when this directory is included. `obj-$(CONFIG_PROC_FS) += proc.o` adds the procfs interface when procfs is enabled.

## Control flow
There is no runtime control flow in this file. Kbuild evaluates the object assignments and links the selected objects into the containing built-in archive or module context.

## Dependencies
The file depends on the parent build system including `drivers/nubus`. It depends on `CONFIG_PROC_FS` for optional `proc.o`; the core objects themselves rely on architecture support and runtime checks in the C files.

## Integration points
`nubus.o` provides bus scanning and resource parsing, `bus.o` provides Linux driver-model registration for NuBus devices and drivers, and `proc.o` provides `/proc/nubus` and `/proc/bus/nubus` views.

## Risks
Because `nubus.o` and `bus.o` are unconditional once the directory builds, architecture gating must happen at the parent level or inside runtime init paths. The procfs object is cleanly gated by `CONFIG_PROC_FS`.

## Test/build signals
A successful build includes `nubus.o` and `bus.o`; with `CONFIG_PROC_FS=y`, it also includes `proc.o`. Runtime signs are NuBus bus registration and, on Macintosh NuBus machines, slot scanning logs and optional procfs entries.
