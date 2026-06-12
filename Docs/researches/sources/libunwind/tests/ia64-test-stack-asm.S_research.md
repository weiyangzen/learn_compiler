# Research: sources/libunwind/tests/ia64-test-stack-asm.S

## Purpose
Builds an IA-64 synthetic stack and backing-store recursion chain so unwind code can inspect deep frames with alternating locals and NaT-marked registers.

## Important APIs/Data Structures
- macros/constants: SAVED_SP_OFF, SAVED_RP_OFF, SAVED_PFS_OFF, SAVED_RNAT_OFF, SAVED_BSP_OFF, SAVED_BSPSTORE_OFF, FRAME_SIZE, SET_LOC, SET_NAT

## Control Flow
The assembly starts in `stack_it`, switches to a synthetic stack/backing store for the current iteration, optionally allocates an extra local on even iterations, and either recurses or calls `do_unwind_tests` at the base case. `touch_all` then materializes many locals, forcing unwind metadata to describe a wide register window.

## Dependencies
- headers: "ia64-test-stack.h"

## Integration Points
- Includes `ia64-test-stack.h` and exports `stack_it`, `touch_all`, and `do_unwind_tests` entry points expected by a companion driver.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.

## Test/Build Signals

