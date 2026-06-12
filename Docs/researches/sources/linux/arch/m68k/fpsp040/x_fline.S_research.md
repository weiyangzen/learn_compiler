# Research: sources/linux/arch/m68k/fpsp040/x_fline.S

## Purpose
Handles F-line exceptions on the 68040 by separating true illegal F-line instructions from FPSP-managed unimplemented instructions and a special `fmovecr` encoding case.

## Important APIs/Data Structures
- Exported entry point: `fpsp_fline`.
- External dependencies: `real_fline`, `fpsp_unimp`, `uni_2`, `mem_read`, `fpsp_fmt_error`.
- Uses `fpsp.h` exception-frame fields such as `EXC_VEC`, `EXC_PC`, `EXC_SR`, `EXC_EA`, `CMDREG1B`, `E_BYTE`, and `T_BYTE`.

## Control Flow
- First checks whether the stacked vector is already the unimplemented-instruction vector; if so, it branches directly to `fpsp_unimp`.
- Otherwise it builds a local frame, reads the faulting instruction word via `mem_read`, and tests for the `fmovecr` with non-zero `<ea>` encoding.
- `fix_stack`, `ck_rev`, and `fix_con` rewrite the stack/FSAVE layout into the unimplemented-instruction shape expected by the FPSP core, update `FPIAR`/PC, populate `CMDREG1B`, set the unimplemented flag, and branch to `uni_2`.
- Non-matching instructions restore state and branch to `real_fline`.

## Dependencies
- Includes `fpsp.h`.
- Depends on safe instruction-memory reads through `mem_read`.
- Uses shared FPSP formatting/error conventions.

## Integration Points
- Serves as the front door for vector-11 F-line activity before dispatching either into the FPSP emulation core or the OS illegal-instruction handler.
- The `fmovecr` stack rewrite is specifically designed to make later FPSP code reuse the normal unimplemented-instruction pipeline.

## Risks
- Stack-frame rewriting is architecture-specific and brittle; version-byte mistakes would misformat the exception frame.
- The path distinguishes several subtly different causes sharing one vector, so decode bugs can misroute legal instructions.
- `mem_read` failure behavior is external and must match this handler’s assumptions.

## Test/Build Signals
- No embedded tests.
- Linkage to `fpsp_unimp`, `uni_2`, `mem_read`, and `real_fline` is required.
- Validation should include true F-line illegals, unimplemented FP instructions, and `fmovecr` encodings with non-register destinations.
