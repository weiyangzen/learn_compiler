# Research: sources/linux/arch/m68k/fpsp040/gen_except.S
## Purpose
`gen_except` converts software-detected FPSP status into a reportable 68040 exception frame when an emulated operation should trap on return. It compares user enable bits from `USER_FPCR` with accumulated exception bits in `USER_FPSR`, repairs idle/unimplemented/busy fsave frames, and decides whether execution can resume or must re-enter the kernel as a real exception.

## Important APIs/Data Structures
The exported entry point is `.global gen_except`. The file defines `exc_tbl`, a jump table ordered by exception priority, and internal handlers such as `commonE1`, `commonE3`, `ovfl_unfl`, `no_match`, and `no_exc`. It relies heavily on `fpsp.h` fields like `FPCR_ENABLE`, `FPSR_EXCEPT`, `E_BYTE`, `T_BYTE`, `CMDREG1B`, `CMDREG3B`, `NMNEXC`, `FPSR_SHADOW`, `UFLG_TMP`, and `RES_FLG`.

## Control Flow
`gen_except` first classifies the current fsave frame as idle, unimplemented, or busy. For busy and unimplemented frames it copies/repairs command and operand fields so the outgoing frame reflects the emulated operation, then ORs in the software `FPSR`. For idle frames it backs `a7` up to fabricate an unimplemented frame context. After frame repair it ANDs enabled exceptions against pending exception bits, uses `bfffo` into `exc_tbl`, and jumps to per-priority handlers. `commonE1` and `commonE3` set `E1` or `E3`, clear stale `U`/`E1` state as needed, and fall into cleanup. `no_match` handles the IEEE case where overflow is disabled but inexact is enabled. `no_exc` restores registers and returns to completion when no trap should be reported.

## Dependencies
The file imports `real_trace`, `fpsp_done`, and `fpsp_fmt_error`. It depends on the shared frame layout in `fpsp.h`, on upstream kernels having already accumulated status in `USER_FPSR`, and on callers setting `UFLG_TMP`/`RES_FLG` to distinguish unsupported-format versus unimplemented-instruction paths.

## Integration Points
This is the bridge between math/emulation kernels and the outer trap handlers. `kernel_ex.S`, `do_func.S`, `res_func.S`, `scale.S`, and transcendental kernels all feed exception bits here through `USER_FPSR`. The output of this file determines whether control returns through `fpsp_done`, a repaired `frestore`, or a real exception label supplied by the OS integration layer.

## Risks
Frame conversion is intricate, especially the busy-frame `CMDREG3B` reconstruction and the unsupported-data-type `E3` path. A wrong decision here can either lose required traps or spuriously re-trap user code. The `no_exc` path restores architectural state manually, so any mismatch with the standard handler prologue/epilogue can corrupt registers or FP state.

## Test/Build Signals
The file documents exception priority explicitly and contains defensive frame-size checks that branch to `fpsp_fmt_error` on unexpected layouts. The presence of explicit idle/unimplemented/busy handling and comments about IEEE overflow-plus-inexact behavior are strong validation signals. There is no standalone test harness; build-time linkage to `fpsp_done` and format-error handlers is required.
