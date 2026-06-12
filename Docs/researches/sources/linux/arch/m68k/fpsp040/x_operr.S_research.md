# Research: sources/linux/arch/m68k/fpsp040/x_operr.S

## Purpose
Implements operand-error exception handling for the 68040 FPSP, especially the awkward move-out-to-integer cases where the 040 hardware can produce garbage or spuriously signal operand error for certain largest-negative values.

## Important APIs/Data Structures
- Exported entry point: `fpsp_operr`.
- External helpers: `mem_write`, `real_operr`, `real_inex`, `get_fline`, `fpsp_done`, `reg_dest`.
- Uses many `fpsp.h` frame fields, including `CMDREG1B`, `STAG`, `FPTEMP_*`, `EXC_EA`, `FPCR_ENABLE`, `FPSR_EXCEPT`, and `USER_*` save areas.

## Control Flow
- Saves the user/FPU state, then checks whether the instruction is opclass 3 (move-out style); non-opclass-3 cases fall to `operr_end` and are delegated to `real_operr`.
- For byte/word/long destinations, dedicated branches (`operr_long`, `operr_word`, `operr_byte`) inspect source tags and packed temporary values.
- The code distinguishes true operand errors from the known false-positive hardware cases, stores corrected integer results via `operr_store`, and handles NaN/infinity/overflow edge cases with `store_max` and sign repair paths.
- `enabled`, `not_enabled`, `ck_inex`, and `take_inex` decide whether to surface the exception to `real_operr`, to convert it into an inexact exception, or to finish locally through `fpsp_done`.

## Dependencies
- Includes `fpsp.h`.
- Depends on shared integer-destination helpers (`reg_dest`) and safe memory writes (`mem_write`).
- Assumes the exact 68040 temporary-result formats described in the large header note.

## Integration Points
- Sits between raw 68040 operand-error traps and the OS-visible handlers, correcting hardware behavior to match 68881/68882 compatibility expectations.
- Bridges floating-point exception state to integer register or memory destinations.

## Risks
- The code hardcodes several very specific false-positive patterns; maintenance without the hardware context is risky.
- Integer destination handling depends on correct interpretation of opclass, size bits, source tag, and temporary operand format simultaneously.
- Because it may reroute to `real_inex`, exception-priority interactions are subtle.

## Test/Build Signals
- No self-tests in the file.
- Strong design signal comes from the detailed hardware notes documenting each special case.
- Runtime validation should include NaN-to-integer, infinity-to-integer, true conversion overflow, and the three largest-negative false-positive cases for byte/word/long destinations.
