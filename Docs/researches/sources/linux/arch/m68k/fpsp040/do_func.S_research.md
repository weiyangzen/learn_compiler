# Research: sources/linux/arch/m68k/fpsp040/do_func.S
## Purpose
`do_func` is the unimplemented-instruction dispatcher for the 68040 FPSP path. It decodes the emulated floating-point opcode from `CMDREG1B`, handles special FMOVECR dispatch directly, short-circuits illegal encodings, and routes supported operations to per-function kernels or forced-result helpers.

## Important APIs/Data Structures
The main entry point is `.global do_func`; the local error exit is `.global serror`. The file defines canonical extended constants such as `PONE`, `PZERO`, `PINF`, `QNAN`, and signed `PI/2` values that are loaded into `fp0` for forced-result cases. It consumes stack-frame fields from `fpsp.h`, especially `CMDREG1B`, `STAG`, `ETEMP`, `USER_FPCR`, `CU_ONLY`, and `STORE_FLG`. Public helpers like `snzrinx`, `szero`, `sinf`, `sone`, `spi_2`, `szr_inf`, and `sopr_inf` provide common result shaping for jump-table targets.

## Control Flow
`do_func` first clears `CU_ONLY`, then checks whether the encoded opclass/source bits match FMOVECR; if so it jumps straight to `smovcr`. Otherwise it masks the extension word to 7 bits, rejects values `>= 0x38` via `serror`, combines the opcode with the source tag (`STAG`) to form an index, and jumps through `tblpre`. Before the jump it points `a0` at `ETEMP`, strips user FPCR state down to precision/mode, and sets hardware `fpcr` to zero so software kernels run with controlled state. The rest of the file implements special-case helpers and per-op prefilters such as `sslogn`, `sslog10`, `sslog2`, and `sslognp1`, which detect sign, unit inputs, or singularities before tail-calling shared math kernels or exception helpers.

## Dependencies
The file imports exception helpers `t_dz2`, `t_operr`, `t_inx2`, and `t_resdnrm`; NaN and normalization helpers `dst_nan`, `src_nan`, `nrm_set`, and `sto_cos`; the jump table base `tblpre`; and math kernels including `slogn`, `slog10`, `slog2`, `slognd`, `slog10d`, `slog2d`, `smod`, `srem`, `sscale`, and `smovcr`. `fpsp.h` provides all frame offsets and bit definitions.

## Integration Points
`get_op` and the top-level FPSP handlers prepare `ETEMP`, `FPTEMP`, tag bytes, and `CMDREG1B` before entering this file. The jump through `tblpre` is the central handoff into transcendental and arithmetic kernels. Return values are expected in `fp0` and, for `fsincos`, also `fp1`. Exception state is accumulated in `USER_FPSR` through imported `t_*` helpers, and `STORE_FLG` is used to tell later stages not to overwrite architecturally correct results.

## Risks
Dispatch correctness depends on the combined opcode/tag index matching the layout of the external jump tables; any drift there misroutes operations silently. The code assumes source operands have already been normalized enough that only normalized or denormalized cases remain. `serror` only sets `STORE_FLG` and returns, so callers must interpret that state correctly or illegal encodings could fall through with stale register contents.

## Test/Build Signals
The file has Motorola version headers and extensive comments describing the dispatch contract, jump-table indexing, and result register conventions. It exposes many `.global` symbols that other FPSP objects rely on, and it includes `fpsp.h`, so build success depends on the shared frame-layout header remaining consistent. Comments around `sslog*` special cases and forced constants provide strong behavioral intent even though the file contains no standalone self-test code.
