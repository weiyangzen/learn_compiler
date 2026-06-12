# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-dbg-defs.h

## Purpose
This header defines the debug-data CSR layout for Octeon parts. It lets software interpret a single hardware debug register that exposes clock-multiplier and selector information with model-specific field views.

## Important APIs/Data Structures
- `CVMX_DBG_DATA` is the CSR address.
- `union cvmx_dbg_data` provides a generic `s` layout plus model-specific overlays such as `cn30xx` and `cn38xx`.
- The union uses `u64` plus endian-sensitive bitfield structs so callers can read one CSR value and interpret it using the right model view.

## Control Flow
There is no executable logic in the file. The effective runtime branch happens in callers: read `CVMX_DBG_DATA`, determine the active Octeon model elsewhere, then choose the matching overlay inside `union cvmx_dbg_data`.

## Dependencies
- Requires `CVMX_ADD_IO_SEG(...)` and Octeon CSR access helpers from other headers.
- Bitfield decoding depends on `__BIG_ENDIAN_BITFIELD`.
- Correct interpretation depends on the caller already knowing the SoC family/model.

## Integration Points
- Low-level debug, clock, and bring-up code can use this CSR to inspect multiplier and selector state.
- Diagnostic utilities may print model-specific fields from the appropriate union member.

## Risks
- The same `u64` value has different interpretations on different chips, so choosing the wrong union overlay yields plausible but false diagnostics.
- This header gives no helper function for model dispatch, which increases the chance of ad hoc misuse.

## Test/Build Signals
- Build signal is successful inclusion anywhere the union is referenced.
- Runtime validation comes from reading the CSR on known hardware and comparing decoded fields against expected clock or PLL configuration.
