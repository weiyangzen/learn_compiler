# Research: sources/linux/arch/m68k/fpsp040/x_unimp.S

## Purpose
Implements the core 68040 FPSP handler for unimplemented floating-point instructions. It captures machine state, decodes operands, runs the software implementation, stores the result when appropriate, and posts any resulting exceptions.

## Important APIs/Data Structures
- Exported entry points: `fpsp_unimp`, `uni_2`.
- External helpers: `get_op`, `do_func`, `sto_res`, `gen_except`, `fpsp_fmt_error`.
- Uses `fpsp.h` frame fields such as `USER_DA`, `USER_FP0`, `USER_FPCR`, `USER_FPSR`, `UFLG_TMP`, and `STORE_FLG`.

## Control Flow
- `fpsp_unimp` creates the local frame and executes `fsave`; `uni_2` is a shared re-entry point used by `x_fline.S`.
- The handler validates the FSAVE version byte, clears transient FPSR/FPCR state, and resets the unsupported-data flag.
- `get_op` fetches operands into FPSP temporaries, `do_func` dispatches the software emulation routine, and a second `fsave` captures any new exception state.
- If `STORE_FLG` is clear, `sto_res` writes the library result into the user-selected destination.
- `gen_except` posts exceptions and returns to the main system path.

## Dependencies
- Includes `fpsp.h`.
- Depends on the entire FPSP decode/execute pipeline: operand fetch, function dispatch, result storage, and exception generation.

## Integration Points
- Central execution path for table-dispatched unimplemented instructions.
- Used directly by the vector handler and indirectly by `x_fline.S` after it rewrites certain `fmovecr` cases into unimplemented format.

## Risks
- This file assumes the FSAVE frame version is valid and aborts otherwise; any mismatched frame producer breaks all emulation.
- It clears FPSR/FPCR state before emulation, so changes here could affect exception visibility package-wide.
- Result storage is conditional on `STORE_FLG`, making silent no-store bugs possible if upstream handlers set it incorrectly.

## Test/Build Signals
- No file-local tests.
- Build linkage to `get_op`, `do_func`, `sto_res`, and `gen_except` is mandatory.
- Validation should cover emulated instructions that store results, instructions that intentionally suppress store-back, and cases entered through both `fpsp_unimp` and `uni_2`.
