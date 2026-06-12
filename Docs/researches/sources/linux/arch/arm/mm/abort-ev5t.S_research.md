# Research: sources/linux/arch/arm/mm/abort-ev5t.S

## Purpose
This file implements the ARMv5T early-abort classifier. It adds Thumb handling and an explicit `LDRD` exception so that read instructions are not misclassified as writes.

## Important APIs/Data Structures
The entry point is `v5t_early_abort`. Important helper interfaces are `do_thumb_abort` and `teq_ldrd` from `abort-macro.S`; together they normalize two architectural cases where the generic write indicator would otherwise be wrong.

## Control Flow
The handler reads FSR/FAR, runs the Thumb-specific path first, then reads the ARM instruction, disables user access, clears FSR bit 11, checks whether the instruction is `LDRD`, and if not tests bit 20 to decide whether to set the write bit before jumping to `do_DataAbort`.

## Dependencies
Dependencies are `<linux/linkage.h>`, `<asm/assembler.h>`, `abort-macro.S`, CP15 fault registers, and the common `do_DataAbort` target.

## Integration Points
`Makefile` enables this object via `CONFIG_CPU_ABRT_EV5T`. It is part of the wider abort-family contract where all backends provide `r0 = FAR`, `r1 = normalized FSR`, and then tail-call `do_DataAbort`.

## Risks
This code assumes the `LDRD` pattern check is sufficient to correct the v5T false-write case. Any architectural variant not covered by the macro could still propagate the wrong access type into the generic fault logic.

## Test/Build Signals
The build signal is `CONFIG_CPU_ABRT_EV5T`. Runtime signals are correct user-visible fault behavior for Thumb `LDRSB` and ARM `LDRD` aborts, especially on write-protected mappings where misclassification would change signal behavior.
