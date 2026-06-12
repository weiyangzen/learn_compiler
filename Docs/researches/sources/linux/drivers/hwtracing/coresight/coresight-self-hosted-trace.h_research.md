# Research: sources/linux/drivers/hwtracing/coresight/coresight-self-hosted-trace.h

## Purpose
Provides tiny Arm self-hosted trace helpers for reading and writing `TRFCR_EL1`. This supports drivers that need to control trace filtering through the architected trace-filter control register.

## Important APIs/data structures
Defines `read_trfcr()` and `write_trfcr(u64 val)`. There are no structures; the API is a pair of inline system-register accessors.

## Control flow
Callers read the current trace filter control value with `read_sysreg_s(SYS_TRFCR_EL1)`. Writes use `write_sysreg_s()` followed by `isb()` so subsequent execution observes the updated trace-filter control state.

## Dependencies
Depends only on `asm/sysreg.h` and the architecture-provided `SYS_TRFCR_EL1` system register definition.

## Integration points
Included by Arm CoreSight trace-source code that needs self-hosted trace control. It complements ETM/ETE register programming by controlling the CPU-side trace filtering register.

## Risks
This header assumes the target architecture exposes `TRFCR_EL1`; callers must ensure the register is valid in their build/runtime context. Missing the `isb()` after writes would be unsafe, and this helper correctly includes it.

## Test/build signals
Compile coverage verifies the sysreg name exists for the target architecture. Runtime signals are correct trace enable/filter behavior when source drivers program TRFCR.
