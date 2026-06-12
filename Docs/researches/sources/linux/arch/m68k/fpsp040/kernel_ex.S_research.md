# Research: sources/linux/arch/m68k/fpsp040/kernel_ex.S
## Purpose
`kernel_ex.S` centralizes FPSP-side exception synthesis for arithmetic kernels. Its `t_*` routines either build a default result in `fp0` and set software FPSR bits when traps are disabled, or mark the frame so `gen_except.S` can report a real exception when traps are enabled.

## Important APIs/Data Structures
Public entry points include `t_dz`, `t_dz2`, `t_operr`, `t_unfl`, `t_ovfl`, `t_ovfl2`, `t_inx2`, `t_frcinx`, `t_extdnrm`, `t_resdnrm`, `dst_nan`, and `src_nan`. The file defines canonical values `mns_inf`, `pls_inf`, `nan`, and `huge`. It manipulates `USER_FPSR`, `FPCR_ENABLE`, `FPCR_MODE`, `STAG`, `WB_BYTE`, `STICKY`, `E_BYTE`, `ETEMP`, `FP_SCR1`, and the sign/condition-code masks from `fpsp.h`.

## Control Flow
Each exception helper follows a consistent pattern. `t_dz`/`t_dz2` test divide-by-zero enable state, choose signed infinity or report-only status, and optionally set `STORE_FLG`. `t_operr` sets operand-error status and either loads a default NaN or marks the frame as trap-only. `t_unfl` fabricates a signed zero exceptional operand in `FP_SCR1`, sets underflow/inexact accrued bits, optionally prepares writeback metadata for a trap-enabled underflow, calls `unf_sub` to round according to precision and mode, then returns the computed subnormal or zero in `fp0`. `t_ovfl`/`t_ovfl2` set overflow status, optionally create trap metadata, and delegate final rounded overflow-result selection to `ovf_r_k`.

## Dependencies
The file imports `ovf_r_k`, `unf_sub`, and `nrm_set`. It depends on the shared `fpsp.h` masks and on callers having placed exceptional operands in `ETEMP` or via `a0` as documented. Other helper labels later in the file, such as `t_frcinx`, `t_extdnrm`, and NaN handlers, are intended as shared services for many transcendental kernels.

## Integration Points
Nearly every math kernel in this subset branches to these helpers for exceptional exits. `do_func.S`, `scale.S`, `setox.S`, `sacos.S`, `sasin.S`, `satanh.S`, `scosh.S`, `slog2.S`, and `slogn.S` all rely on this file to translate edge cases into uniform FPSP-visible status and results. `gen_except.S` then interprets the accumulated `USER_FPSR` state.

## Risks
These routines encode IEEE corner-case policy in one place, so subtle bit mistakes propagate globally. The trap-enabled underflow/overflow paths also mutate writeback metadata (`STAG`, `WB_BYTE`, `STICKY`, `E_BYTE`), which is easy to break if callers do not provide the expected operand form. Several helpers promise not to corrupt the architectural destination when `STORE_FLG` is set, making caller cooperation mandatory.

## Test/Build Signals
The file has unusually detailed comments describing enabled versus disabled trap behavior for divide-by-zero, operand error, underflow, and overflow. The exported symbol surface is large and clearly intended for cross-file reuse, which makes unresolved references a strong build-time indicator. There are no standalone tests, but the comments around exception-bit masks and result construction provide a concrete behavioral checklist.
