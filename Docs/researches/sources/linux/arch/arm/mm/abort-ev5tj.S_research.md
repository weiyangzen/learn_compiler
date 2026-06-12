# Research: sources/linux/arch/arm/mm/abort-ev5tj.S

## Purpose
This backend handles ARMv5TJ early data aborts, covering both Thumb and Jazelle-era mode distinctions before entering the shared abort handler.

## Important APIs/Data Structures
Its public entry point is `v5tj_early_abort`. It reuses `do_thumb_abort` and `teq_ldrd`, and it checks `PSR_J_BIT` in `r5` to detect Java/Jazelle mode, where this decoder intentionally declines to reinterpret the instruction.

## Control Flow
The handler captures FSR/FAR, clears bits 10 and 11, tests `PSR_J_BIT`, and if Jazelle is active it branches directly to `do_DataAbort`. Otherwise it runs Thumb handling, optionally fetches the ARM instruction, disables userspace access, checks for `LDRD`, sets bit 11 only for stores, and tail-calls the common fault logic.

## Dependencies
It depends on linkage/assembler headers, `abort-macro.S`, CPSR mode bits, and the external `do_DataAbort` routine.

## Integration Points
The file is built under `CONFIG_CPU_ABRT_EV5TJ`. It is effectively the v5T path plus a mode gate for Jazelle-capable cores.

## Risks
The biggest risk is that Jazelle faults are intentionally passed through without instruction reinterpretation, so any expectation of more detailed classification in that mode would be wrong. Like the other early handlers, it also risks a second fault while reading the aborted instruction.

## Test/Build Signals
Build selection is controlled by `CONFIG_CPU_ABRT_EV5TJ`. Runtime validation should focus on correct classification across ARM state, Thumb state, and Jazelle-mode fall-through.
