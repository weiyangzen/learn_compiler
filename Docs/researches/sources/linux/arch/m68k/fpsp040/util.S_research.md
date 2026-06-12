# Research: sources/linux/arch/m68k/fpsp040/util.S

## Purpose
Provides shared FPSP utility code for decoding instruction fields, computing overflow/underflow result substitutes, reading the faulting F-line word, and storing integer conversion outputs into data registers.

## Important APIs/Data Structures
- Exported entry points: `ovf_r_k`, `ovf_r_x2`, `ovf_r_x3`, `ovf_res`, `get_fline`, `g_rndpr`, `g_opcls`, `g_dfmtou`, `unf_sub`, `reg_dest`.
- Lookup tables `tblovfl` and `tblunf` encode result-selection by rounding precision and mode.
- Prebuilt result constants such as `EXT_PINF`, `EXT_PLRG`, `SGL_PLRG`, `DBL_PLRG`, plus zero/small underflow substitute constants.
- Uses `fpsp.h` frame fields like `CMDREG*`, `FPCR_*`, `ETEMP`, `FPTEMP`, and `WBTEMP`.

## Control Flow
- `ovf_r_x2` and `ovf_r_x3` inspect exception class, force-precision bits, and opcode details to choose the precision that `ovf_res` should synthesize.
- `ovf_res` indexes `tblovfl`, selects the correct rounded overflow substitute, and reapplies sign.
- `get_fline` reads the user opcode word through external `mem_read`; `g_rndpr`, `g_opcls`, and `g_dfmtou` decode rounding precision, opclass, and destination format from stacked command words.
- `unf_sub` mirrors `ovf_res` for underflow substitution.
- `reg_dest` uses a family of register-specific write stubs (`byte_d*`, `word_d*`, `long_d*`) to store integer results to the intended data register.

## Dependencies
- Includes `fpsp.h`.
- Uses external `mem_read` to access user instruction memory safely.
- Assumes specific 68040 command-word layouts and FPSP frame conventions.

## Integration Points
- Called by the exception handlers in `x_ovfl.S`, `x_unfl.S`, `x_operr.S`, and `x_store.S`.
- Centralizes decode logic so many handlers can share one interpretation of opclass, format, and rounding mode.
- `reg_dest` is the bridge from floating-point exception handling into integer register write-back.

## Risks
- This file encodes many architectural bitfield rules in one place; decode mistakes propagate widely across exception behavior.
- Overflow/underflow substitute selection is table-driven and sensitive to precision/mode indexing.
- `reg_dest` hardcodes per-register stubs, so register-number bugs become incorrect architectural state writes.

## Test/Build Signals
- No file-local tests.
- Strong link-time signals exist because many handlers import these entry points.
- Runtime validation should cover all rounding modes, opclasses, integer destination sizes, and both E1/E3 exception-frame variants.
