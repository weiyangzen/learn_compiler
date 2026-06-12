# Research: sources/linux/arch/m68k/fpsp040/x_snan.S

## Purpose
Handles signaling-NaN exceptions for the 68040 FPSP, including masked conversion to quiet NaNs for floating destinations, special garbage/corrected behavior for integer destinations, and enabled-trap reporting through a busy frame.

## Important APIs/Data Structures
- Exported entry point: `fpsp_snan`.
- External helpers: `get_fline`, `mem_write`, `real_snan`, `real_inex`, `fpsp_done`, `reg_dest`.
- Uses `fpsp.h` frame fields such as `FPCR_ENABLE`, `FPSR_EXCEPT`, `EXC_VEC`, `VER_TMP`, `CMDREG1B`, and `USER_*`.

## Control Flow
- Saves state and first checks whether SNAN trapping is enabled.
- Masked SNANs call `move_out`, which handles integer destination sizes (`sto_long`, `sto_word`, `sto_byte`) and floating destinations (`dst_nan`) differently, including writes to memory or data registers.
- After masked handling, `ck_inex` may still raise `real_inex` if inexact is enabled and pending.
- Enabled SNANs optionally perform `move_out` for move-out instructions, then `report_snan` expands the frame into a busy frame and branches to `real_snan`.
- `end_snan` similarly builds a busy frame and finishes through `fpsp_done` when the exception is masked.

## Dependencies
- Includes `fpsp.h`.
- Needs instruction decoding and memory/register store helpers from elsewhere in the FPSP.
- Assumes busy-frame formatting rules for both original and revised 68040 FSAVE versions.

## Integration Points
- Bridges the raw SNAN trap to either quiet-result write-back or OS exception delivery.
- Reuses the same integer/memory write helpers as operand-error handling.
- Frame rewriting ensures later handlers observe a standard busy-state format.

## Risks
- The handler combines destination-type decoding, quiet-NaN synthesis, and frame-format conversion in one file, making regressions easy.
- Incorrect busy-frame sizing for version `$40` versus `$41` would corrupt exception unwind state.
- Integer-destination SNAN behavior is architecture-specific and not intuitive from generic IEEE rules.

## Test/Build Signals
- No self-tests.
- Build requires the shared decode/store helpers and the real SNAN/inexact exits.
- Runtime validation should cover masked and enabled SNANs, move-out versus non-move-out instructions, and byte/word/long integer destinations.
