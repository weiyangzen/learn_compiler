# Research: sources/linux/arch/m68k/fpsp040/x_store.S

## Purpose
Provides the common store path used by FPSP overflow and underflow handlers to write an internally formatted extended result either to an FP register or to memory in extended, double, or single format.

## Important APIs/Data Structures
- Exported entry points: `store`, `dest_ext`, `dest_dbl`, `dest_sgl`.
- Local `fpreg_mask` table converts FP register numbers into dynamic `fmovemx` masks.
- External helpers: `mem_write`, `get_fline`, `g_opcls`, `g_dfmtou`, `reg_dest`.
- Uses `fpsp.h` fields like `E_BYTE`, `CMDREG1B`, `CMDREG3B`, `USER_FP0`..`USER_FP3`, and `EXC_EA`.

## Control Flow
- `store` first distinguishes E3-frame register destinations from E1-frame store semantics.
- `sto_fp` writes directly to the selected FP register, then mirrors `%fp0`-`%fp3` back into `USER_FPn` shadows because later exception exits restore those registers from the frame.
- For opclass-3 memory destinations, `g_dfmtou` selects `dest_ext`, `dest_sgl`, or `dest_dbl`.
- `dest_dbl` and `dest_sgl` manually repack extended-format sign, exponent, and mantissa fields into the target format and call `mem_write`.
- `dest_sgl` also special-cases a data-register destination through `get_fline` and `reg_dest`.

## Dependencies
- Includes `fpsp.h`.
- Depends on decode helpers in `util.S` and safe user-memory writes through `mem_write`.
- Assumes the source operand is already rounded as needed; the comments explicitly note no extra rounding is attempted during format conversion.

## Integration Points
- Called by `x_ovfl.S` and `x_unfl.S` after they synthesize a compatible result.
- Acts as the final architectural write-back step for exception handlers.
- Tightly coupled to the FPSP shadow-register restore convention for `%fp0`-`%fp3`.

## Risks
- Manual bit repacking for single/double is easy to break and explicitly omits additional rounding.
- Register-destination behavior differs between E1 and E3 paths, so frame-class confusion would write to the wrong place.
- The code relies on upstream callers to provide a correctly normalized or denormalized internal operand.

## Test/Build Signals
- No embedded tests.
- Link-time dependencies on `mem_write`, `g_opcls`, `g_dfmtou`, and `reg_dest` are direct.
- Validation should cover memory versus FP-register destinations, `%fp0`-`%fp3` shadow updates, and single/double stores near infinity boundaries.
