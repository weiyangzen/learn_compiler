# Research: sources/linux/arch/nios2/kernel/Makefile

## Purpose
This Makefile controls which objects are compiled for the local architecture subtree, adding `head.o`, `cpuinfo.o`, `entry.o`, `insnemu.o`, `irq.o`, `nios2_ksyms.o` to the build. Conditional selections are driven by `CONFIG_KGDB`, `CONFIG_MODULES`, `CONFIG_NIOS2_ALIGNMENT_TRAP`.

## Important APIs/Data Structures
- Kbuild object lists add build products like `head.o`, `cpuinfo.o`, `entry.o`, `insnemu.o`, `irq.o`, `nios2_ksyms.o`.

## Control Flow
- Kbuild evaluates the object assignments top-to-bottom and appends `head.o`, `cpuinfo.o`, `entry.o`, `insnemu.o`, `irq.o`, `nios2_ksyms.o` when their guards match the active configuration.

## Dependencies
- Conditional build edges are keyed off `CONFIG_KGDB`, `CONFIG_MODULES`, `CONFIG_NIOS2_ALIGNMENT_TRAP`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- A successful build should compile or at least schedule objects like `head.o`, `cpuinfo.o`, `entry.o`, `insnemu.o`, `irq.o`, `nios2_ksyms.o` from this manifest.
