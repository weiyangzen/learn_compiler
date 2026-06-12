# Research: sources/linux/arch/mips/include/asm/switch_to.h

## Purpose
Defines the architecture-specific context-switch helpers and macro glue behind `switch_to()` on MIPS. It coordinates FPU, DSP, watch register, LL/SC, coprocessor, and CPU-feature state transitions between tasks.

## Important APIs/Data Structures
Key structs: `struct task_struct`, `struct thread_info`. Prominent macros/constants: `__mips_mt_fpaff_switch_to`, `__clear_r5_hw_ll_bit`, `__clear_software_ll_bit`, `switch_to`.

## Control Flow
Control flow is mostly macro-based and heavily gated by `CONFIG_*` and CPU capability checks. Context switch paths clear load-linked state, optionally rebalance FPU affinity, save and restore auxiliary execution state, and finally hand off to the low-level switch routine.

## Dependencies
Direct dependencies: `asm/cpu-features.h`, `asm/watch.h`, `asm/dsp.h`, `asm/cop2.h`, `asm/fpu.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Called from the scheduler’s context-switch path and tied to `task_struct` thread state, watchpoint support, FPU/DSP/cop2 management, and CPU errata workarounds.

## Risks
Very high. A missed state component causes cross-task leakage or hard-to-reproduce corruption. Changes must be validated across 32/64-bit, MT/FPU, watch, and LL/SC corner cases.

## Test/Build Signals
Build behavior depends on `CONFIG_MIPS_MT_FPAFF`, `CONFIG_MIPS_FP_SUPPORT`. The file is mostly declarative and is centered on exported types rather than callable code paths.
