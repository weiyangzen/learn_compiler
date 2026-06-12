# Research: sources/linux/arch/loongarch/include/asm/asmmacro.h

## Purpose
This header provides a large library of reusable LoongArch assembly macros for task switching, exception entry, FPU/vector state save and restore, and other low-level context-management tasks. It is one of the core abstraction layers for architecture assembly code.

## Important APIs/Data Structures
Important macro families include `cpu_save_nonscratch`, `cpu_restore_nonscratch`, `fpu_save_csr`, `fpu_restore_csr`, and many additional save/restore and exception-handling helpers throughout the file. The `TASK_STRUCT_OFFSET` definition switches behavior between 64-bit and 32-bit task layouts, and the header depends on generated offsets plus register-definition headers.

## Control Flow
The macros encode many common control-flow templates used by low-level assembly: saving preserved registers, branching on feature bits like LBT support, sequencing FPU state transitions, and structuring exception entry/exit. Because the file is macro-heavy, its “flow” is realized when other assembly sources expand these building blocks.

## Dependencies
It depends on `linux/sizes.h`, `asm/asm-offsets.h`, `asm/regdef.h`, `asm/fpregdef.h`, and `asm/loongarch.h`, plus configuration symbols such as `CONFIG_64BIT` and `CONFIG_CPU_HAS_LBT`. The emitted code must match the layouts produced by the generated offsets header.

## Integration Points
Any low-level LoongArch assembly dealing with task state, exceptions, or FPU/vector context will include this header. Its contracts also align with the prototypes in `asm-prototypes.h` and the register-size abstractions in `asm.h`.

## Risks
This header is a macro concentration point, so a bug can affect many assembly files simultaneously. Feature-gated save/restore paths are especially risky because they must preserve exact ordering and layout across multiple optional hardware extensions.

## Test/Build Signals
The immediate signal is successful assembly of dependent low-level sources using these macros. Runtime validation includes correct task switching, exception entry, and FPU/vector context preservation on CPUs with different feature combinations.
