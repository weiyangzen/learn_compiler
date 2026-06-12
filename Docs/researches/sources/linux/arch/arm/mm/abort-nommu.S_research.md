# Research: sources/linux/arch/arm/mm/abort-nommu.S

## Purpose
This file supplies the early-abort entry point for CPUs without a CP15 MMU fault model. It provides a minimal path into the generic data-abort handler by zeroing the unavailable FSR/FAR state.

## Important APIs/Data Structures
The only symbol is `nommu_early_abort`. It writes `0` to `r0` and `r1` to stand in for FAR and FSR, then branches to `do_DataAbort`.

## Control Flow
Execution is linear: clear the two fault-result registers and tail-call the shared abort handler.

## Dependencies
It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, the common abort calling convention, and `do_DataAbort`.

## Integration Points
This backend is selected by `CONFIG_CPU_ABRT_NOMMU`. It pairs naturally with NOMMU or MPU-style CPU selections in `Kconfig` and `Makefile`.

## Risks
There is intentionally no fault classification detail here. Any higher layer expecting meaningful FSR/FAR contents must tolerate zeros on these cores.

## Test/Build Signals
Build selection is through `CONFIG_CPU_ABRT_NOMMU`. Runtime validation is basic: NOMMU data aborts should still reach the generic abort path without attempting unsupported CP15 reads.
