# Research: sources/linux/arch/hexagon/kernel/Makefile

## Purpose
This Makefile defines the Hexagon architecture kernel object set and the configuration gates that decide which low-level sources participate in the build. It is the build-time map for boot, trap, syscall, VM, DMA, KGDB, module, SMP, and stacktrace support in this architecture slice.

## Important APIs/Data Structures
The key interfaces are Kbuild variables such as `always-$(KBUILD_BUILTIN)`, `obj-y`, and `obj-$(CONFIG_...)`. Notable groupings are the always-generated linker script `vmlinux.lds`, the base boot object `head.o`, the VM support objects `vm_entry.o vm_events.o vm_switch.o vm_ops.o vm_init_segtable.o vm_vectors.o`, and feature-gated pieces like `smp.o`, `kgdb.o`, `module.o`, `hexagon_ksyms.o`, `dma.o`, and `stacktrace.o`.

## Control Flow
There is no runtime control flow, but Kbuild evaluation determines the architecture initialization path by selecting which objects exist in the final image. The comments identify the VM object cluster as required for the Hexagon Virtual Machine model, making that grouping structurally significant.

## Dependencies
The file depends on standard Kbuild semantics and on configuration symbols such as `CONFIG_SMP`, `CONFIG_KGDB`, `CONFIG_MODULES`, `CONFIG_HAS_DMA`, and `CONFIG_STACKTRACE`. It also depends on `vmlinux.lds.S` being transformed into the built linker script named in `always-$(KBUILD_BUILTIN)`.

## Integration Points
This file integrates all listed Hexagon kernel sources into the architecture build. Changes here directly control whether files like `setup.c`, `signal.c`, `time.c`, `vdso.c`, or `vm_entry.S` can participate in link-time integration.

## Risks
Incorrect object lists or config guards can create silent feature gaps, missing symbols at link time, or boot failures if foundational pieces like `head.o` or VM entry code are omitted. Because low-level architecture code often has weak compile isolation, a small Makefile mistake can fail late in the link or boot process.

## Test/Build Signals
The immediate signals are whether `arch/hexagon/kernel` compiles and links and whether optional configs pull in the expected objects. Link failures involving missing VM, KGDB, DMA, or module symbols are the most direct indicators of a bad edit here.
