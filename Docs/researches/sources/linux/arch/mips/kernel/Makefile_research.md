# Research: sources/linux/arch/mips/kernel/Makefile

## Purpose
Defines which core MIPS kernel objects, timer backends, clocksource implementations, SMP/vector files, tracing support, and crash/early-printk helpers are built for a given configuration.

## Important APIs/Data Structures
The practical API is the collection of `obj-*`, `always-*`, and per-file flag assignments, including selections for `cpu-probe.o` vs `cpu-r3k-probe.o`, clockevent/clocksource backends, BMIPS/CPS vectors, kexec/crash pieces, and early console support.

## Control Flow
Kbuild evaluates configuration symbols and expands the object lists accordingly, deciding which architecture sources are linked into `vmlinux` and which assembly/linker helpers are always generated.

## Dependencies
Depends on Kbuild and a wide range of `CONFIG_*` symbols from the MIPS architecture menu. It directly couples to every source file listed here and indirectly to link-order-sensitive init and exception code.

## Integration Points
Acts as the central build integration point for the MIPS kernel subtree, translating architecture configuration into concrete linked objects and per-file compiler flag tweaks.

## Risks
Wrong object selection can omit essential exception, timer, or CPU-detection code and still produce a linked kernel. Build-time conditionals here are effectively part of the architecture's feature matrix.

## Test/Build Signals
Primary signals are build logs, link success, and expected object presence for chosen configs. There is no runtime behavior except through the objects this manifest decides to include.
