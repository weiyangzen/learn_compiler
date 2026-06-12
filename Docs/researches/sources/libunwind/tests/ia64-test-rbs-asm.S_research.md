# Research: sources/libunwind/tests/ia64-test-rbs-asm.S

## Purpose
Implements the IA-64 register backing store stress harness used to verify unwinding across manually switched backing stores, stacked register windows, and preserved NaT state.

## Important APIs/Data Structures
- macros/constants: SAVED_SP_OFF, SAVED_RP_OFF, SAVED_PFS_OFF, SAVED_RNAT_OFF, SAVED_BSP_OFF, SAVED_BSPSTORE_OFF, FRAME_SIZE, SPILL, LD_LOC, CK_LOC

## Control Flow
The file first defines a `SPILL(n)` family of synthetic callees that switch to per-iteration stack and backing-store memory, call the next function descriptor, then restore saved IA-64 machine state. `loadup` seeds many local registers from memory, recursively drives the spill chain, and validates recovered register contents through the `CK_LOC` checks before returning status via `r8`.

## Dependencies
- headers: "ia64-test-rbs.h"

## Integration Points
- Includes `ia64-test-rbs.h` for stack sizing and exports `loadup`, `resumption_point`, and a large `rbs_spill_N` family for C-side test drivers.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.

## Test/Build Signals

