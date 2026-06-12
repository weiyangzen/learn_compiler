# Research: sources/linux/arch/arm/mm/abort-ev7.S

## Purpose
This is the simplest ARMv7 early-abort backend. It only snapshots FSR/FAR, disables user access, and hands control to the generic data-abort handler without local instruction decoding.

## Important APIs/Data Structures
The only exported routine is `v7_early_abort`. It reads CP15 `c5`/`c6` into `r1`/`r0`, calls `uaccess_disable`, and then tail-branches to `do_DataAbort`.

## Control Flow
`v7_early_abort` runs linearly: read fault status, read fault address, disable user access, jump to `do_DataAbort`, and terminate via `ENDPROC`.

## Dependencies
It depends on the low-level abort ABI, `<linux/linkage.h>`, `<asm/assembler.h>`, CP15 fault registers, and the external common handler.

## Integration Points
`Makefile` builds it when `CONFIG_CPU_ABRT_EV7` is selected. It complements the more complicated v4/v5/v6 files by assuming the architecture already provides enough fault metadata that local opcode reinterpretation is unnecessary.

## Risks
Its simplicity means it cannot correct any CPU-specific false-write encoding the way the older handlers do. If an ARMv7-class implementation needed such a quirk fix, it would have to be added elsewhere.

## Test/Build Signals
The build signal is `CONFIG_CPU_ABRT_EV7`. Runtime success is basic: the handler should always reach `do_DataAbort` with valid FAR/FSR values and without mode-specific decode side effects.
