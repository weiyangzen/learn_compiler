# Research: sources/linux/arch/m68k/ifpsp060/src/fplsp.S

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_b5024134a051_0001: lines 1-9822
- chunk_f6c097cd8acf_0002: lines 9823-10980

## Synthesized Findings

### chunk_b5024134a051_0001 lines 1-9822

# Chunk Research: chunk_b5024134a051_0001

Source path: `sources/linux/arch/m68k/ifpsp060/src/fplsp.S`
Line range: 1-9822

## Overview

This chunk is the first 9,822 lines of Motorola's M68060 floating-point library support package source `fplsp.S`. It starts with the 060ILSP branch-table ABI, defines the shared stack-frame layout and floating-point status/control constants, implements public wrappers for most transcendental and selected dyadic operations, and contains the core software kernels for trigonometric, inverse trigonometric, exponential, logarithmic, scaling, remainder, and operand-tagging behavior.

The requested range is not the whole file. It stops immediately after the `qnan` constant and the first comment line for `t_dz()`, before most exception-finalization helpers and simple arithmetic entry points. Many visible routines therefore end by branching to handlers such as `t_inx2`, `t_catch`, `t_operr`, `src_zero`, and `norm` whose implementations are outside this chunk.

## APIs

The first API surface is a fixed branch table near the file top. Each table slot is a `bra.l` to a public routine followed by a zero `short`, and the table is padded with `align 0x400`. Visible branch-table entries include acos/asin/atan/atanh/cos/cosh/exp/expm1/getexp/getman/log/log1p/log10/log2/mod/rem/scale/sin/sincos/sinh/tan/tanh/10**x/2**x plus basic arithmetic, abs, neg, sqrt, int, and intrz entries. Some branch-table targets are defined inside this chunk, while basic arithmetic targets such as `_fadds_`, `_faddd_`, `_faddx_`, `_fsubs_`, `_fmuls_`, `_fdivs_`, `_fabss_`, `_fnegs_`, `_fsqrts_`, `_fints_`, and `_fintrzs_` are only referenced here and are implemented later in the file.

This chunk defines public single/double/extended entry wrappers for these operations:

- Monadic transcendental operations: `_fsins_`, `_fsind_`, `_fsinx_`, `_fcoss_`, `_fcosd_`, `_fcosx_`, `_fsinhs_`, `_fsinhd_`, `_fsinhx_`, `_flognp1s_`, `_flognp1d_`, `_flognp1x_`, `_fetoxm1s_`, `_fetoxm1d_`, `_fetoxm1x_`, `_ftanhs_`, `_ftanhd_`, `_ftanhx_`, `_fatans_`, `_fatand_`, `_fatanx_`, `_fasins_`, `_fasind_`, `_fasinx_`, `_fatanhs_`, `_fatanhd_`, `_fatanhx_`, `_ftans_`, `_ftand_`, `_ftanx_`, `_fetoxs_`, `_fetoxd_`, `_fetoxx_`, `_ftwotoxs_`, `_ftwotoxd_`, `_ftwotoxx_`, `_ftentoxs_`, `_ftentoxd_`, `_ftentoxx_`, `_flogns_`, `_flognd_`, `_flognx_`, `_flog10s_`, `_flog10d_`, `_flog10x_`, `_flog2s_`, `_flog2d_`, `_flog2x_`, `_fcoshs_`, `_fcoshd_`, `_fcoshx_`, `_facoss_`, `_facosd_`, `_facosx_`, `_fgetexps_`, `_fgetexpd_`, `_fgetexpx_`, `_fgetmans_`, `_fgetmand_`, `_fgetmanx_`, `_fsincoss_`, `_fsincosd_`, and `_fsincosx_`.
- Dyadic operation wrappers: `_frems_`, `_fremd_`, `_fremx_`, `_fmods_`, `_fmodd_`, `_fmodx_`, `_fscales_`, `_fscaled_`, and `_fscalex_`.
- Internal callable kernels exported with `global`: `ssin`, `scos`, `ssind`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `setox`, `setoxd`, `setoxm1`, `setoxm1d`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, `scosh`, `scoshd`, `ssinh`, `ssinhd`, `stanh`, `stanhd`, `slogn`, `slognd`, `slognp1`, `slognp1d`, `satanh`, `satanhd`, `slog10`, `slog10d`, `slog2`, `slog2d`, `stwotox`, `stwotoxd`, `stentox`, `stentoxd`, `sscale`, `smod`, `srem`, and `tag`.

The wrapper calling convention is consistent: arguments arrive on the caller stack at offsets from `%a6` after `link %a6,&-LOCAL_SIZE`; single/double inputs are loaded with `fmov.s` or `fmov.d`, extended inputs are copied as three longwords; operands are stored in local extended slots (`FP_SRC`, `FP_DST`), classified by `tag`, and the result is returned in `%fp0`. `fsincos` is special because its internal kernel produces sine/cosine in `%fp0/%fp1`, then the wrapper swaps stack-saved FP registers before returning so the public register ordering matches the package ABI.

## Control Flow

Lines 561-4889 are generated-looking public templates. Each monadic wrapper saves `%d0-%d1/%a0-%a1`, user `%fpcr/%fpsr`, and `%fp0/%fp1`; clears the FPCR for internal extended round-to-nearest work; loads the source operand; calls `tag`; clears selected saved FPSR bits with `andi.l &0x00ff00ff,USER_FPSR(%a6)`; passes the original rounding mode/precision in `%d0`; dispatches on `STAG`; restores registers; and returns. Dispatch is mostly:

- `NORM` -> the operation-specific normalized kernel, such as `ssin`, `scos`, `slogn`, `setox`, or `satan`.
- `ZERO` -> a simple special handler or constant loader, such as `src_zero`, `ld_pone`, `ssincosz`, or `ld_pzero`.
- `INF` -> operation-specific infinity behavior, such as `src_inf`, `sopr_inf`, `spi_2`, `setoxm1i`, `src_one`, `t_operr`, or `ssincosi`.
- `QNAN` -> `src_qnan` or `ssincosqnan`.
- Other visible non-normal values -> denormal kernels such as `ssind`, `slognd`, `setoxd`, `sgetmand`, or the dyadic source-denormal handlers.

The dyadic wrappers follow the same prologue/epilogue but classify both destination and source operands into `DTAG` and `STAG`. Their main branch is on the source tag, with the destination tag left available to later `smod_*`, `srem_*`, and `sscale_*` special-case helpers. The core dyadic arithmetic for normal and denormal finite operands is in `smod`, `srem`, and `sscale`.

The trigonometric kernels use fast and slow argument reduction. For `ssin`, `scos`, and `ssincos`, small finite arguments below roughly `2**(-40)` return `x` or `1`; usual arguments below `15*pi` reduce via `PITBL`; larger finite arguments use `SREDUCEX`, an iterative extended-precision reduction by multiples of `pi/2`. Reduced arguments are evaluated with split polynomial forms using coefficients `SINA*` and `COSB*`, with quadrant/sign selection controlled by the integer quotient. `stan` uses analogous `PITBL` reduction and `REDUCEX`, then evaluates either `tan(r)` or `-cot(r)` using rational polynomials `TANP*` and `TANQ*`.

The inverse trig kernels are layered. `satan` has three paths: table-driven `atan(F)+atan(u)` for `1/16 <= |x| < 16`, a small odd polynomial for smaller values, and `sign*pi/2 + atan(-1/x)` or `sign*(pi/2 - tiny)` for large values. `sasin` calls `satan` on `x/sqrt((1-x)(1+x))`, with exact `+-pi/2` for `|x| == 1` and invalid operation for `|x| > 1`. `sacos` calls `satan` on `sqrt((1-x)/(1+x))`, doubles the result, returns zero or pi at `x == +-1`, and raises invalid operation for out-of-domain inputs. `satanh` builds `z = 2|x|/(1-|x|)`, calls `slognp1`, scales by signed one-half, and uses divide-by-zero or invalid operation at and beyond `|x| == 1`.

The exponential family uses range reduction by multiples of `log(2)/64`, table reconstruction from `EEXPTBL` or `TEXPTBL`, and polynomial approximations for `exp(r)-1`. `setox` implements `exp(x)` with small, normal, near-overflow, and definite overflow/underflow paths. `setoxm1` implements `exp(x)-1`, with separate high-accuracy logic for `|x| < 1/4`, table reconstruction for medium arguments, and saturation toward `-1 + tiny` for very negative arguments. `stwotox` and `stentox` share the `expr` reconstruction path after translating `2**x` or `10**x` into the same `2**(M+M') * 2**(j/64) * exp(r)` form.

The log family uses table and near-one algorithms. `slogn` normalizes `x` into `2**k * y`, chooses a nearby `F` from a 64-entry `LOGTBL`, computes `u=(y-F)/F` via tabulated `1/F`, and reconstructs `k*log(2)+log(F)+log(1+u)`. Near one it uses the odd polynomial in `u=2(x-1)/(x+1)`. `slognd` first normalizes denormal inputs manually using `bfffo` and adjusts the exponent offset. `slognp1` either returns tiny signed inputs directly, handles `1+x` near one with extra cancellation care, or falls back into the shared log paths. `slog10`/`slog2` call natural log and multiply by `1/log(10)` or `1/log(2)`, with a fast exact power-of-two path for `slog2`.

`sscale` truncates the source exponent operand to an integer scale amount, normalizes denormal destinations when needed, synthesizes a power-of-two factor, and multiplies under the user's FPCR so `t_catch2` can reconcile overflow/underflow/denormal cases. `smod` and `srem` implement binary long-division style remainder: normalize absolute `X` and `Y`, compute quotient bits and remainder via shifts/subtractions, handle IEEE remainder tie-to-even behavior, restore signs, store the quotient byte in `FPSR_QBYTE`, and finish through exception catch paths.

`tag` is the final complete routine in the chunk. It classifies extended-format memory operands by exponent, j-bit, and mantissa into `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, or unnormalized paths. It calls `unnorm_fix` for exponent-nonzero values with a clear j-bit, but `unnorm_fix` is outside this chunk.

## State

The stack frame is defined by `LOCAL_SIZE = 192` and a base `LV = -LOCAL_SIZE`. The code uses fixed offsets under `%a6` for saved integer registers, saved FP registers, user FPCR/FPSR/FPIAR, source/destination extended operands, FP scratch operands, integer scratch slots, tag bytes, condition code bytes, quotient byte, and special condition flags. These offsets are shared by almost every wrapper and kernel, so local layout is a hard ABI inside this assembly file.

The code keeps the user FPCR/FPSR separate from internal computation state. Most kernels run with FPCR cleared, then restore user precision and rounding immediately before the final operation that should raise/capture architectural exceptions. A one-byte "last operation" code in `%d1` (`FMUL_OP`, `FDIV_OP`, `FADD_OP`, or `FMOV_OP`) is passed to catch handlers so later exception code can interpret the final FP operation.

Important mutable local state includes:

- `STAG` and `DTAG`, operand type bytes returned by `tag`.
- `FPSR_CC`, `FPSR_QBYTE`, `FPSR_EXCEPT`, and `FPSR_AEXCEPT` shadow fields in `USER_FPSR`.
- `FP_SRC`, `FP_DST`, `FP_SCR0`, and `FP_SCR1`, which hold extended operands and synthesized constants.
- Operation-specific aliases such as `ADJN`, `INT`, `ENDFLAG`, `SCALE`, `ADJSCALE`, `SC`, `ONEBYSC`, `ADJK`, `SignX`, `SignY`, `SignQ`, `Mod_Flag`, and `Sc_Flag`.
- Temporarily saved FPU registers on `%sp`, especially `%fp2-%fp5` in reduction and polynomial paths.

Large static state is embedded as tables and coefficients: `PITBL`, `ATANTBL`, `EEXPTBL`, `LOGTBL`, `TEXPTBL`, polynomial coefficients for sin/cos/tan/atan/exp/log families, and constants such as `PI`, `PIBY2`, `TWOBYPI`, `LOG2`, `LOG10`, `INV_L2`, and `INV_L10`.

## Dependencies

This chunk depends on the m68k/68060 assembler dialect supporting Motorola syntax including `set`, `global`, `link`, `movm.l`, `fmovm.x`, `fmovm.l`, `fmov.x`, `fb*` floating branches, `bfffo`, and PC-relative table addressing. It assumes the 68881/68040-style FPU register model exposed on 68060 plus software emulation for unsupported or unimplemented cases.

Internal dependencies visible in this chunk are dense. The public wrappers call `tag` and then call operation kernels. The higher-level kernels call each other: `sasin`, `sacos`, and `satanh` call `satan` or `slognp1`; `scosh`, `ssinh`, and `stanh` call `setox` or `setoxm1`; `slog10`, `slog2`, and their denormal variants call `slogn`/`slognd`; `stwotox` and `stentox` share `expr`.

Many required helpers are referenced but not implemented within the requested range. These include exception result handlers (`t_dz`, `t_operr`, `t_unfl`, `t_ovfl`, `t_catch`, `t_catch2`, `t_inx2`, `t_pinx2`, `t_minx2`, `t_extdnrm`, `t_resdnrm`), special operand loaders/propagators (`src_zero`, `dst_zero`, `src_inf`, `dst_inf`, `sopr_inf`, `setoxm1i`, `src_one`, `ld_pone`, `ld_pzero`, `spi_2`, `ssincosz`, `ssincosi`, `ssincosqnan`, `sop_sqnan`), dyadic source/destination special-case dispatchers (`smod_snorm`, `smod_szero`, `smod_sinf`, `smod_sdnrm`, `srem_snorm`, `sscale_snorm`, and peers), and normalization helpers (`norm`, `unnorm_fix`). They are later in the same source file, beyond line 9822.

The branch table also depends on later arithmetic entry points for add/sub/mul/div/abs/neg/sqrt/int/intrz. Those entries are part of the public table but are not defined in this chunk.

## Risks

- The branch table is position-sensitive ABI. Reordering, removing padding, or changing the `bra.l` plus `short 0x0000` pattern can break callers that branch by table offset.
- The local frame offsets are shared globally by hand-written assembly. Any offset drift can corrupt operands, saved registers, FPSR/FPCR shadows, or exception metadata.
- The code relies on exact final-instruction sequencing for exception capture. Moving `fmov.l %d0,%fpcr`, changing the "last operation" byte, or inserting extra FP instructions before a `t_*` branch can change flags and traps.
- Constants and table entries are precision-critical. Many comments explicitly rely on split high/low constants, exact products, cancellation, or table values with special low-bit properties.
- The wrapper tag dispatch appears to handle `NORM`, `ZERO`, `INF`, `QNAN`, and "else denorm"; `SNAN` and `UNNORM` handling depends on `tag`, `unnorm_fix`, and later NaN/special-case routines. A naive reading could miss signaling NaN behavior because `tag` returns `QNAN` for visible NaN classification in this chunk.
- Several kernels call other kernels with temporary operands stored on the stack and `%d0` forced to zero for internal round-to-nearest extended precision. Stack cleanup and user FPCR restoration are fragile around these calls.
- `smod`/`srem` normalize denormal operands manually and maintain quotient bits in integer registers. Off-by-one exponent bias changes or quotient-byte sign mistakes would affect IEEE remainder semantics.
- The chunk boundary cuts before exception handlers, so final flag, trap, NaN payload, denormal result, and overflow/underflow behavior cannot be fully validated from this chunk alone.

## Unresolved Cross-Chunk References

- Lines after 9822 define the exception and result-finalization routines that most kernels branch to; without them, the exact FPSR accrued bits, trap enable behavior, NaN construction, rounding, and denormal handling remain unresolved.
- `norm` and `unnorm_fix` are referenced by `sgetexpd`, `sgetmand`, `sscale`, and `tag`, but their implementations are outside the requested range.
- Special-case source/destination routines for zeros, infinities, NaNs, sincos paired results, and dyadic operation dispatch are referenced before being defined later.
- Basic arithmetic branch-table entries are visible but their implementations begin after the requested chunk.
- The comment at line 9822 starts the `t_dz()` section but the actual `t_dz` code is outside the chunk, so divide-by-zero behavior for log/atanh paths is only a visible dependency here.


### chunk_f6c097cd8acf_0002 lines 9823-10980

# Chunk Research: chunk_f6c097cd8acf_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/fplsp.S`
Line range: 9823-10980

## Overview

This chunk covers late shared support code for the Motorola 68060 floating-point library support package. It starts in the comment block for divide-by-zero transcendental exception helpers, then defines exception synthesis routines, fixed-result helpers for NaN/zero/infinity/one/pi-over-two cases, thin wrappers around native 68060 FPU operations, special-case dispatch for `fmod`, `frem`, and `fscale`, and mantissa normalization utilities.

The code is assembly-level glue around the package-local exception frame pointed to by `%a6`, source and destination extended operands pointed to by `%a0` and `%a1`, and the 680x0 floating-point registers. Most routines return in `%fp0`, update `USER_FPSR` or its condition-code subfields, and sometimes install `USER_FPCR` into `%fpcr` to deliberately generate a hardware exception for the operating system to observe.

## APIs

- `t_dz` and `t_dz2` handle divide-by-zero results for transcendental emulation. `t_dz` derives the result sign from `SRC_EX(%a0)`; `t_dz2` enters the negative-infinity path directly. If DZ is disabled, they return signed infinity in `%fp0`; if enabled, they restore saved `%fp0` from `EXC_FP0(%a6)` and use `%fp1 / 0` to create the event.
- `t_operr` handles operand-error exceptions. With OPERR disabled it returns the local `qnan` constant in `%fp0`; with OPERR enabled it restores saved `%fp0`, saves `%fp2`, computes `+INF * 0` in `%fp2`, then restores `%fp2`.
- `t_unfl` and `t_unfl2` synthesize underflow by multiplying tiny extended constants. `t_unfl` branches by source sign; `t_unfl2` forces the negative path.
- `t_ovfl`, `t_ovfl2`, and `t_ovfl_sc` synthesize overflow by multiplying huge extended constants. `t_ovfl_sc` is the `fscale` variant and preserves/derives `INEX2` based on destination precision and lost mantissa bits.
- `t_catch`, `t_catch2`, `t_inx2`, `t_pinx2`, and `t_minx2` merge the live `%fpsr` into `USER_FPSR` and optionally synthesize an inexact event by adding `pls_tiny` to `+1` in `%fp1`. `t_inx2` uses floating condition branches to select positive, negative, or zero handling.
- `t_extdnrm` and `t_resdnrm` move a denormal input to `%fp0` under the user's FPCR and merge the resulting `%fpsr`; `t_extdnrm` additionally ORs in underflow/inexact masks.
- `sto_cos` is an fsincos hook that returns immediately because `%fp0` and `%fp1` already contain sine/cosine results.
- `dst_qnan` and `src_qnan` force `%fp0` to the destination or source QNaN and set `FPSR_CC` to NaN, including the negative condition bit when the operand sign byte is negative.
- `_fadds_`, `_faddd_`, `_faddx_`, `_fsubs_`, `_fsubd_`, `_fsubx_`, `_fmuls_`, `_fmuld_`, `_fmulx_`, `_fdivs_`, `_fdivd_`, `_fdivx_`, `_fabss_`, `_fabsd_`, `_fabsx_`, `_fnegs_`, `_fnegd_`, `_fnegx_`, `_fsqrts_`, `_fsqrtd_`, `_fsqrtx_`, `_fints_`, `_fintd_`, `_fintx_`, `_fintrzs_`, `_fintrzd_`, and `_fintrzx_` expose direct native FPU operations for single, double, and extended arguments laid out on the stack.
- `src_zero`, `dst_zero`, `ld_pzero`, `ld_mzero`, `src_inf`, `dst_inf`, `ld_pinf`, `ld_minf`, `szr_inf`, `sopr_inf`, `setoxm1i`, `src_one`, `ld_pone`, `ld_mone`, `spi_2`, `ld_ppi2`, and `ld_mpi2` are fixed-result helpers used by transcendental special cases.
- `ssincosz`, `ssincosi`, and `ssincosqnan` support `fsincos` zero, infinity, and QNaN cases, setting `%fp1` for cosine and routing `%fp0` through the common result/exception helpers.
- `smod_sdnrm`, `smod_snorm`, `smod_szero`, `smod_sinf`, `srem_sdnrm`, `srem_snorm`, `srem_szero`, and `srem_sinf` dispatch special source/destination type combinations to `smod`, `srem`, `t_operr`, `dst_qnan`, `smod_zro`/`srem_zro`, or `smod_fpn`/`srem_fpn`.
- `sscale_snorm`, `sscale_sdnrm`, `sscale_szero`, and `sscale_sinf` dispatch `fscale` special cases to `sscale`, `dst_zero`, `dst_inf`, `dst_qnan`, or `t_operr`.
- `sop_sqnan` selects destination QNaN over source QNaN when both operands are visible.
- `norm` normalizes the mantissa of an extended-precision operand in memory and returns the left-shift count in `%d0`.
- `unnorm_fix` converts an unnormalized extended-precision operand in memory into a normalized, denormalized, or zero encoding and returns the corresponding operand tag in `%d0`.

## Control Flow

Exception helpers follow a common pattern: set software-visible FPSR bits first, check the relevant enable bit in `FPCR_ENABLE(%a6)`, and either return the architectural default result or deliberately perform a floating operation that raises the enabled exception. Divide-by-zero uses signed `1 / 0`; operand error uses `+INF * 0`; underflow and overflow use tiny or huge extended constants. The enabled-exception paths preserve the logical result by restoring `%fp0` from the saved exception frame or by using a scratch FP register to trigger the exception.

Overflow and underflow helpers also refresh condition codes from `%fpsr`: they move `%fpsr` to `%d0`, rotate it by 8, and store the low byte to `FPSR_CC(%a6)`. The negative overflow path ORs in the negative bit before storing condition codes. `t_ovfl_sc` has additional control flow for `fscale`: it inspects rounding precision bits from `%d0`, copies a denormal destination into `FP_SCR0`, calls `norm`, then checks precision-specific discarded mantissa bits before deciding whether to set `INEX2`.

Inexact handling is shared by `t_catch`, `t_catch2`, and the explicit `t_*inx2` helpers. `t_catch2` branches directly into `inx2_work`; `t_catch` falls through the header into `t_inx2`. `t_inx2` tests the current floating result with `fblt` and `fbeq`, then routes to negative, zero, or positive inexact handling. If `INEX2` is not enabled, `inx2_work` returns after updating software FPSR state; otherwise it installs `USER_FPCR` and uses `%fp1` to create the inexact event.

The fixed-result helpers are mostly sign tests and tail branches. Source-based helpers test `SRC_EX(%a0)`; destination-based helpers test `DST_EX(%a1)`. The final loaders materialize IEEE single-precision encodings for zero, infinity, and one into `%fp0` and update `FPSR_CC`. The pi-over-two helpers load extended constants and then branch to inexact helpers because the literal result should accrue `INEX2`.

The native-operation wrappers are straight-line ABI adapters. Single and double binary wrappers temporarily clear `%fpcr` for the first load, restore the original `%fpcr`, then execute the arithmetic operation with the source stack operand. Extended binary wrappers load the destination with `fmovm.x` and operate on the second extended operand. Unary wrappers execute the corresponding FPU instruction directly from the stack argument.

The `fmod`/`frem`/`fscale` special-case dispatchers are type-tag decision trees driven by `DTAG(%a6)` while the source tag is encoded by the entry point name. Normal and denormal destination cases route to the main computational routines; zero, infinity, and NaN combinations route to result helpers or `t_operr`. Shared `smod_zro`/`srem_zro` computes `FPSR_QBYTE` sign from source XOR destination signs and returns signed zero based on the destination. Shared `smod_fpn`/`srem_fpn` computes the quotient-byte sign, then either handles denormal destination via `t_resdnrm` or returns the destination value with condition code sign fixup.

`norm` uses `bfffo` to find the first set bit in the high mantissa word. If the high word is nonzero, it left-shifts the high and low words together, bringing upper low-word bits into the high word with `bfextu`. If the high word is zero, it scans the low word, shifts it into the high word, clears the low word, and adds 32 to the returned shift distance.

`unnorm_fix` first determines how far the mantissa would need to shift for full normalization. If both mantissa words are zero, it preserves only the sign bit in the exponent and returns `ZERO`. Otherwise it compares the shift count against the unbiased exponent. If the adjusted exponent can remain positive, it updates the exponent, calls `norm`, and returns `NORM`. If the exponent would underflow to zero, it shifts only enough to create a denormal mantissa, clears the exponent magnitude, and returns `DENORM`.

## State

- `%a6` points at the package local frame containing `USER_FPSR`, `USER_FPCR`, `FPCR_ENABLE`, `FPSR_CC`, `FPSR_QBYTE`, `DTAG`, saved `%fp0` at `EXC_FP0`, and scratch extended operands such as `FP_SCR0`.
- `%a0` is normally the source operand pointer for source-special-case helpers and exception sign checks. Some paths temporarily repoint it, such as `t_ovfl_sc` using `FP_SCR0(%a6)` and `smod_fpn` using `DST(%a1)` before calling `t_resdnrm`.
- `%a1` is the destination operand pointer for destination-special-case helpers and dyadic special-case dispatch.
- `%fp0` is the primary return/result register. `%fp1` is used as source/cosine result scratch and as an inexact/DZ trigger scratch. `%fp2` is temporarily used by `t_operr` and is explicitly saved/restored.
- `%d0` carries FPCR mode/precision into several helpers, receives `%fpsr` snapshots, and is the return tag or shift count for `norm`/`unnorm_fix`. `%d1` is used for precision, type-tag, exponent, and sign scratch. `norm` saves/restores `%d2` and `%d3`.
- `USER_FPSR` is updated with condition-code masks (`neg_mask`, `inf_mask`, `nan_mask`, `z_bmask`) and exception/accrued exception masks (`dzinf_mask`, `opnan_mask`, `unfinx_mask`, `ovfinx_mask`, `inx2a_mask`, `ovfl_inx_mask`).
- Local constants in this chunk include huge/tiny extended operands, the QNaN constant from the immediately preceding lines, and `ppiby2`/`mpiby2` extended pi-over-two literals.

## Dependencies

- The chunk depends on frame-offset and bit-mask definitions earlier in the file: `SRC_EX`, `DST_EX`, `DST`, `SRC`, `LOCAL_*`, `FTEMP_*`, `FP_SCR0_*`, `USER_FPSR`, `FPCR_ENABLE`, `FPSR_CC`, `FPSR_QBYTE`, `EXC_FP0`, operand tags (`NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`), and exception masks/bits.
- It calls or branches to computational routines defined outside this chunk: `smod`, `srem`, and `sscale` are earlier main implementations for modulo, remainder, and scale.
- It depends on `qnan`, which is defined just before the requested range at line 9818, although the constant is referenced inside this chunk by `t_operr` and `ssincosi`.
- It calls the local `norm` helper from `t_ovfl_sc` and `unnorm_fix`; `norm` must preserve `%d2/%d3` because callers rely on their values.
- It depends on 680x0/68881-style FPU and bitfield instructions: `fmov`, `fmovm.x`, `fadd`, `fsub`, `fmul`, `fdiv`, `fabs`, `fneg`, `fsqrt`, `fint`, `fintrz`, floating conditional branches, `bfffo`, and `bfextu`.
- Native wrappers depend on a stack calling convention where return address is at `(%sp)`, single/double unary arguments begin at `0x4(%sp)`, binary single/double wrappers account for the temporary saved `%fpcr`, and extended binary operands are laid out at `0x4(%sp)` and `0x10(%sp)`.
- Correct exception logging depends on the operating system trap path observing hardware exceptions caused after `USER_FPCR` is loaded into `%fpcr`.

## Risks

- The requested range begins inside a comment block and relies on the immediately preceding `qnan` definition. A reader using only this chunk might miss that `qnan(%pc)` is local data, not an external symbol.
- Several routines intentionally trigger hardware floating-point exceptions as a side effect. Reordering the software FPSR updates, FPCR restore, or scratch-register operation can change whether the OS sees DZ, OPERR, OVFL, UNFL, or INEX.
- Enabled-exception paths must not corrupt the logical result. `t_dz` and `t_operr` restore saved `%fp0`; inexact and divide-by-zero use `%fp1`; operand error uses saved/restored `%fp2`. Any scratch register change needs the same preservation discipline.
- `t_ovfl_sc` mutates `%a0` to point at `FP_SCR0` while using saved/restored register masks. Its precision test depends on the exact `%d0` FPCR encoding and on mantissa bit positions for single and double precision.
- Condition-code updates mix byte-sized stores with longword masks. The negative overflow path uses `ori.b &neg_mask,%d0`; because `neg_mask` is a longword-valued constant whose low byte is zero in the definitions, this may be assembler-syntax dependent or inherited source behavior that should be treated carefully before refactoring.
- Native single-precision binary wrappers appear to load and operate from `0x8(%sp)` both times after saving/restoring `%fpcr`, while double wrappers load from `0x8(%sp)` and operate on `0xc(%sp)`. This may reflect the intended ABI layout after stack push/pop, but it is sensitive to call-frame assumptions.
- `norm` assumes at least one mantissa word is nonzero. If called with both `FTEMP_HI` and `FTEMP_LO` zero, the `norm_lo` path's `bfffo`/shift behavior may be undefined or assembler/CPU-specific; `unnorm_fix` guards against this before calling `norm`.
- `unnorm_fix` implements exponent/mantissa repair with bitfield extraction and left shifts. Off-by-one changes around `cmp.w %d0,%d1` or the `exp <= 32` split can misclassify unnormalized operands as normalized, denormal, or zero.
- The special-case dispatchers depend on source entry point naming to encode the source tag. Jumping to the wrong `smod_*`, `srem_*`, or `sscale_*` entry can silently select a different IEEE exception/result rule.

## Unresolved Cross-Chunk References

- The operand tagging routine immediately before this chunk calls `unnorm_fix`; its full classification logic and the `qnan` data definition begin before line 9823.
- The definitions of all frame offsets, operand tags, exception masks, and FPCR/FPSR bit numbers are earlier in the file.
- Main implementations for `smod`, `srem`, and `sscale` are outside this range, so this chunk only shows special-case routing around those algorithms.
- Higher-level transcendental entry points that call `t_dz`, `t_operr`, `t_unfl`, `t_ovfl`, `t_inx2`, and the fixed-result helpers are outside this chunk.
- The OS-level exception frame contract for `EXC_FP0`, `USER_FPCR`, and `USER_FPSR`, plus any C/assembly ABI declarations for the native wrappers, are outside this slice.

