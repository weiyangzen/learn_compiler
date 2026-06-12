# Research: sources/linux/arch/sparc/kernel/asm-offsets.c

## Purpose
Generates assembly-visible offset definitions for SPARC low-level code by emitting `DEFINE()`/`OFFSET()` records through the kbuild offset-generation mechanism.

## Important APIs/Data Structures
- `sparc32_foo()` emits `AOFF_thread_fork_kpsr` on 32-bit builds.
- `sparc64_foo()` emits hibernation saved-context offsets such as `SC_REG_FP`, `SC_REG_CWP`, and `SC_REG_PSTATE` when hibernation is enabled.
- `foo()` emits generic offsets including `AOFF_task_thread`, `AOFF_mm_context`, and `VMA_VM_MM`.

## Control Flow
The file is compiled not for runtime execution but to generate assembly output containing the desired numeric constants. Kbuild then extracts those pseudo-definitions for use by handwritten assembly.

## Dependencies
Depends on `<linux/kbuild.h>`, scheduler/MM structure definitions, and `<asm/hibernate.h>` when applicable.

## Integration Points
Supports SPARC entry, trap, and hibernation assembly code that needs exact C-structure offsets without hard-coding them.

## Risks
Any mismatch between emitted offsets and assembly expectations breaks low-level code. Because generation is config-dependent, optional paths like hibernation must stay synchronized with their consumers.

## Test/Build Signals
Build signal is successful offset-generation during the arch build. There are no runtime tests because the file is purely build-time machinery.
