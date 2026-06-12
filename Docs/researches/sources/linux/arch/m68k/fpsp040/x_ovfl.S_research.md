# Research: sources/linux/arch/m68k/fpsp040/x_ovfl.S

## Purpose
Handles floating-point overflow exceptions for the 68040 FPSP by synthesizing the architecturally correct rounded overflow result, storing it, and then deciding whether to report overflow, inexact, or normal completion.

## Important APIs/Data Structures
- Exported entry point: `fpsp_ovfl`.
- External helpers: `ovf_r_x2`, `ovf_r_x3`, `store`, `real_ovfl`, `real_inex`, `fpsp_done`, `g_opcls`, `b1238_fix`.
- Uses `fpsp.h` fields such as `FPCR_ENABLE`, `FPSR_AEXCEPT`, `E_BYTE`, `CMDREG3B`, `FPR_DIRTY_BITS`, and `FPSR_SHADOW`.

## Control Flow
- Saves the exception state and forcibly sets the accrued-inexact bit because the 040 leaves it unset.
- `ovf_adj` chooses the exceptional operand source (`WBTEMP` for E3 or `ETEMP` for E1), strips the sign into `LOCAL_SGN`, selects the right overflow substitute via `ovf_r_x2` or `ovf_r_x3`, and stores the result.
- Back in `fpsp_ovfl`, the handler checks whether overflow trapping is enabled; if so it restores state and branches to `real_ovfl`.
- If overflow is masked, it checks whether inexact must still trap and may rewrite the vector to `INEX_VEC` before branching to `real_inex`.
- Otherwise it performs dirty-bit fixups, optional bug-1238 handling, and exits through `fpsp_done`.

## Dependencies
- Includes `fpsp.h`.
- Depends on `util.S` for overflow result synthesis and opclass decoding.
- Depends on `x_store.S` for actual destination write-back.

## Integration Points
- Central overflow trap mediator for the FPSP exception pipeline.
- Coordinated with `b1238_fix`, implying hardware-specific post-processing before returning to common FPSP completion.
- Uses the same storage path regardless of whether the architectural destination is memory or an FP register.

## Risks
- Exception-priority handling is subtle because overflow can devolve into an inexact trap after local result storage.
- Dirty-bit clearing and bug-1238 fixups are easy to break and only matter on narrow hardware cases.
- The code assumes `ovf_adj` has already produced the compatible substitute result before trap routing decisions.

## Test/Build Signals
- No embedded tests.
- Build requires linkage with `util.S`, `x_store.S`, and OS exception exit stubs.
- Runtime validation should cover masked versus enabled overflow, E1 versus E3 frames, and opclass-3 destinations whose condition codes must remain unaffected.
