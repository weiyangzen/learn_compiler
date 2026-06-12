# Research: sources/linux/arch/m68k/fpsp040/x_unfl.S

## Purpose
Handles underflow exceptions for the 68040 FPSP by denormalizing the intermediate result to the destination format, rounding it, storing it, and then selecting the proper trap/return path.

## Important APIs/Data Structures
- Exported entry point: `fpsp_unfl`.
- External helpers: `denorm`, `round`, `store`, `g_rndpr`, `g_opcls`, `g_dfmtou`, `real_unfl`, `real_inex`, `fpsp_done`, `b1238_fix`.
- Uses `fpsp.h` frame fields including `FPCR_ENABLE`, `FPSR_EXCEPT`, `FPSR_AEXCEPT`, `CMDREG3B`, `FPR_DIRTY_BITS`, `WBTEMP`, and `FPTEMP`.

## Control Flow
- Saves state, calls `unf_res`, then checks whether underflow trapping is enabled.
- `unf_res` determines the destination precision via `g_rndpr`, chooses the exceptional operand source based on E1/E3, forces precision overrides for `fsglmul`/`fsgldiv`, strips the sign, calls `denorm`, then calls `round`.
- After rounding, the handler distinguishes memory versus FP-register destinations with `g_opcls` and `g_dfmtou`, adjusts exponent bias for non-extended memory denormals, and invokes `store`.
- The top-level path may branch to `real_unfl`, convert the event into `real_inex`, or finish locally via `fpsp_done`, with dirty-bit and bug-1238 fixups as needed.
- `unf_done` sets the accrued-underflow bit if inexact underflow occurred.

## Dependencies
- Includes `fpsp.h`.
- Depends on shared denormalization, rounding, decode, storage, and bug-workaround helpers.
- Relies on exact preservation of `a0` and `d0` between `denorm` and `round`, as documented in comments.

## Integration Points
- Main underflow trap mediator for the FPSP package.
- Uses `x_store.S` for final write-back and `util.S` for precision/opclass decoding.
- Shares post-exception exit policy with the other FPSP handlers.

## Risks
- The preserved-register contract between `denorm` and `round` is fragile and explicitly documented as critical.
- Bias adjustments differ by destination format, so a format decode bug changes the stored denormal.
- Like overflow, underflow may still trigger inexact handling, making exception-order behavior subtle.

## Test/Build Signals
- No self-tests.
- Build depends on the full underflow support stack being present.
- Runtime validation should cover masked versus enabled underflow, E1 versus E3 frames, forced single-precision cases, and memory stores to single/double/extended destinations.
