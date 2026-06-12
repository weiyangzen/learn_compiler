# Research: sources/linux/arch/m68k/fpsp040/x_unsupp.S

## Purpose
Handles 68040 unsupported-data exceptions, notably packed formats, denormalized numbers, and unnormalized numbers. The handler normalizes or repacks operands so the 040 can retry or complete the operation using supported data forms.

## Important APIs/Data Structures
- Exported entry point: `fpsp_unsupp`.
- External helpers: `get_op`, `res_func`, `gen_except`, `fpsp_fmt_error`.
- Uses `fpsp.h` frame fields such as `USER_DA`, `USER_FP0`, `USER_FPCR`, `USER_FPSR`, `CMDREG1B`, `VER_TMP`, and `UFLG_TMP`.

## Control Flow
- Saves user/FPU state and validates the FSAVE version byte.
- Clears FPSR/FPCR control bits, then selectively preserves condition codes for `fmove`-style operations in `unsupp_con` / `fmove_con`.
- Sets `UFLG_TMP` to mark unsupported-data handling, calls `get_op` to fetch and normalize/unpack operands, and calls `res_func` to rebuild the instruction/frame state so hardware can resume.
- Pushes an idle-format word and branches to `gen_except` for final exception posting/return.

## Dependencies
- Includes `fpsp.h`.
- Relies on shared operand-fetch and result-restoration helpers rather than implementing normalization locally.
- Encodes 68040 FSAVE frame version expectations.

## Integration Points
- One of the major FPSP exception-entry handlers alongside `x_unimp.S`.
- Works with `res_func` to hand control back to hardware after software massaging of operand formats.

## Risks
- The file intentionally preserves different subsets of FPSR bits depending on instruction class; getting that mask wrong changes architectural condition-code behavior.
- Unsupported-data processing is delegated, so any contract mismatch with `get_op` or `res_func` can produce retry loops or malformed state.
- The frame-format assumptions are strict and lightly checked.

## Test/Build Signals
- No self-tests.
- Linkage to `get_op`, `res_func`, and `gen_except` is required.
- Runtime validation should include packed-format moves, denormal operands, and `fmove` cases where condition codes must be preserved.
