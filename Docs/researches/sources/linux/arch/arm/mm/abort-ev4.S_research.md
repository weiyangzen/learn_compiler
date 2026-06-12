# Research: sources/linux/arch/arm/mm/abort-ev4.S

## Purpose
This file implements the early data-abort predecode path for ARMv4 cores. Its job is to capture FSR/FAR, inspect the aborted ARM instruction, infer load-versus-store state, and forward normalized state into the common `do_DataAbort` handler.

## Important APIs/Data Structures
The only public entry point is `v4_early_abort`. It reads CP15 fault registers with `mrc`, inspects the aborted instruction at `r4`, clears FSR bits 10 and 11, and reuses bit 11 as the normalized write indicator before branching to `do_DataAbort`.

## Control Flow
`v4_early_abort` fetches `r1 = FSR` and `r0 = FAR`, loads the aborted instruction, disables user access via `uaccess_disable`, then tests bit 20 of the instruction. If the access was a store, it sets FSR bit 11 and tail-branches into `do_DataAbort`.

## Dependencies
The file depends on `<linux/linkage.h>`, `<asm/assembler.h>`, CP15 fault registers, the calling convention described in comments (`r2`, `r4`, `r5` inputs), and the external `do_DataAbort` routine.

## Integration Points
`Makefile` builds this object when `CONFIG_CPU_ABRT_EV4` is selected. The common fault path must treat the rewritten FSR bit layout the same way as other abort backends.

## Risks
It reads the faulting instruction from user space before the generic fault handler runs, and the file comments explicitly note that this can itself fault if I-TLB and D-TLB views differ. It also only handles ARM-state decoding, so Thumb-era quirks are not addressed here.

## Test/Build Signals
Build selection is tied to `CONFIG_CPU_ABRT_EV4`. Runtime confidence comes from early-abort behavior on ARMv4 systems: store faults should arrive at `do_DataAbort` with the normalized write bit set, and load faults should not.
