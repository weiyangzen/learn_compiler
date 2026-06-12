# Research: sources/linux/arch/m68k/ifpsp060/src/fpsp.S

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_bdbd05f041d4_0001: lines 1-7887
- chunk_c2b3d901d179_0002: lines 7888-16686
- chunk_ed23914c7528_0003: lines 16687-24785

## Synthesized Findings

### chunk_bdbd05f041d4_0001 lines 1-7887

# Chunk Research: chunk_bdbd05f041d4_0001

Source path: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 1-7887

## Scope and Role

This chunk is the opening third of Motorola's M68060 Floating Point Software Package (`fpsp.S`). It starts with the package license, the `_060FPSP_TABLE` entry table, the OS callout stubs, stack-frame constants, FPSR/FPCR bit definitions, and shared mathematical constants. It then defines the first wave of FPSP exception handlers and a large part of the transcendental math implementation used by unimplemented floating-point instruction emulation.

The visible code is m68k assembly for privileged exception handling. It expects 68060 exception stack frames, FPU state frames (`fsave`/`frestore`), the processor control register (`pcr`), user/supervisor stack distinctions, and OS-provided instruction/data memory access hooks. It is not a standalone library routine: most handlers restore or synthesize CPU/FPU exception state and then branch to callouts that are resolved through `_060FPSP_TABLE`.

## Visible APIs and Entry Points

- `_060FPSP_TABLE` exposes branch entries for `_fpsp_snan`, `_fpsp_operr`, `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_dz`, `_fpsp_inex`, `_fpsp_fline`, `_fpsp_unsupp`, and `_fpsp_effadd`.
- The callout stubs `_fpsp_done`, `_real_ovfl`, `_real_unfl`, `_real_inex`, `_real_bsun`, `_real_operr`, `_real_snan`, `_real_dz`, `_real_fline`, `_real_fpu_disabled`, `_real_trap`, and `_real_access` indirect through offsets stored before/around `_060FPSP_TABLE`. Each preserves `%d0`, pushes the resolved target address, restores `%d0`, and returns through `rtd`.
- Memory hook stubs `_imem_read`, `_dmem_read`, `_dmem_write`, `_imem_read_word`, `_imem_read_long`, `_dmem_read_byte`, `_dmem_read_word`, `_dmem_read_long`, `_dmem_write_byte`, `_dmem_write_word`, and `_dmem_write_long` use the same table-offset callout pattern.
- Main exception entry points visible in this range are `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_unsupp`, `_fpsp_effadd`, `_fpsp_operr`, `_fpsp_snan`, `_fpsp_inex`, `_fpsp_dz`, `_fpsp_fline`, and `_fpsp_unimp`.
- Shared helper entry points visible here include `fix_skewed_ops`, `funimp_skew`, `_mem_write2`, and `tbl_trans`.
- Math/transcendental helper entry points visible here include `ssin`, `scos`, `ssind`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `setox`, `setoxd`, `setoxm1`, `setoxm1d`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, `scosh`, `scoshd`, and the start of `ssinh`.

## Stack Frame and State Model

- `LOCAL_SIZE` is 192 bytes. The local frame rooted at `%a6` stores saved data/address registers, `fp0`/`fp1`, FPCR/FPSR/FPIAR, decoded opwords, scratch operands (`FP_SRC`, `FP_DST`, `FP_SCR0`, `FP_SCR1`), exception metadata, and special-condition flags.
- `EXC_*` constants model the 68060 exception frame fields: SR, PC, vector offset, effective address, saved data/address registers, and saved FPU registers.
- `USER_FPCR`, `USER_FPSR`, and `USER_FPIAR` hold the user's control/status/instruction-address registers while handlers clear hardware FPCR/FPSR to emulate operations without immediately retrapping.
- `STAG` and `DTAG` classify operands as `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`, or `UNNORM`. These tags feed both exception handling and `tbl_trans` dispatch.
- `SPCOND_FLG` encodes special stack/effective-address cases such as `ftrapcc`, `bsun`, `(a7)+`, `-(a7)`, `fmovm`, and immediate operands. Many supervisor-stack paths shift exception frames manually when an emulated memory operation writes into the current exception frame.
- `STORE_FLG` suppresses destination register stores for operations such as `fcmp` and `ftst`.
- The code uses `FPSR_EXCEPT`, `FPSR_AEXCEPT`, `FPCR_ENABLE`, and condition-code bytes directly. Exception priority is typically found by masking enabled exceptions against `FPSR_EXCEPT` and using `bfffo` over the exception byte.

## Control Flow by Handler

### Overflow and Underflow

`_fpsp_ovfl` and `_fpsp_unfl` have parallel structure. They save the busy FPU frame into `FP_SRC`, save volatile CPU/FPU state, fetch the faulting instruction through `_imem_read_long`, and split fmove-out opclass 3 from other opclasses.

For opclass 0/2-style operations, they correct skewed source formats with `fix_skewed_ops`, tag source and optional destination operands, load dyadic destinations with `load_fpn2`, normalize unnnormalized operands through `unnorm_fix`, and emulate the instruction by indexing `tbl_unsupp` with the command extension. The default result in `fp0` is stored back with `store_fpreg`; the exceptional operand in `fp1` is inserted into an FPU state frame when enabled exceptions must be forwarded.

The disabled-exception path restores state and exits through `_fpsp_done`. Enabled overflow/underflow paths create an exception status in the fsave frame and branch to `_real_ovfl` or `_real_unfl`. If overflow is disabled but inexact is enabled, the overflow handler forces an inexact callout through `_real_inex`. The underflow handler has an extra guard for a 68060 multiplier false-underflow case where the emulated result shows no real underflow; it checks `FPSR_EXCEPT` before reinserting underflow or inexact.

For fmove-out paths, both handlers call `fout` to store the default result, then handle enabled exceptions or trace conversion to `_real_trace`.

### Unsupported Data Type

`_fpsp_unsupp` handles unimplemented data types, including DENORM/UNNORM operands and packed format operations. It saves the user or supervisor stack pointer, fetches the instruction from FPIAR, clears special flags, and separates fmove-out opclass 3 from other operations. Packed opclass two is detected by the opclass/source-format field.

Non-packed input operations call `fix_skewed_ops`, `set_tag_x`, `unnorm_fix`, and optionally `load_fpn2`; then dispatch through `tbl_unsupp`. If no enabled exception is present, results are stored unless the op is `fcmp` or `ftst`. If an enabled exception is present, the code either reinserts a matching fsave exception status or forces overflow/underflow frames when enabled inexact is coupled with disabled overflow/underflow.

Packed input operations call `get_packed`, tag the converted source, emulate through `tbl_unsupp`, and include explicit user/supervisor stack-pointer correction for packed addressing modes. Packed fmove-out loads the source FP register with `load_fpn1`, uses `fout`, and only expects SNAN, OPERR, or INEX as enabled exceptions. Supervisor `-(a7)` packed move-out cases shift the exception frame down and write the default result where the original frame sat.

`fix_skewed_ops` converts 68060-skewed single/double representations for denormals, zeros, infinities, and NaNs back to canonical extended format. `funimp_skew` performs the reverse when a corrected source must be restored to an fsave frame that should look like hardware output.

### Unimplemented Effective Address

`_fpsp_effadd` first checks `pcr` for disabled FPU state, because unimplemented effective-address exceptions can arrive before the higher-priority FPU-disabled condition. If disabled, `iea_disabled` calculates instruction length, builds an FPU-disabled frame, and branches to `_real_fpu_disabled`.

For immediate extended or packed operands, the handler reads instruction-stream data through `_imem_read`, converts packed data with `decbin` when needed, tags operands, loads dyadic destinations, dispatches through `tbl_unsupp`, and stores results with `store_fpreg` unless `STORE_FLG` blocks it. It updates FPIAR/current/next PC fields before returning or reinserting an exception via `frestore`.

For dynamic `fmovm.x`, it calls `fmovm_dynamic`; for control-register `fmovm.l`, it calls `fmovm_ctrl`. Supervisor stack-pointer predecrement/postincrement cases have specialized paths that rewrite the exception stack before returning or tracing. Instruction-fetch failures become access-error frames through `iea_iacc`; data access failures use `iea_dacc`. Both route to `_real_access`.

### OPERR, SNAN, INEX, DZ, FLINE, and Unimplemented Instruction

`_fpsp_operr`, `_fpsp_snan`, and `_fpsp_dz` primarily repair skewed source operands and branch to the corresponding real OS handler. OPERR and SNAN also emulate fmove-out default stores that hardware failed to perform before an enabled exception. Integer fmove-out defaults are stored through `_dmem_write_{byte,word,long}` or `store_dreg_{b,w,l}`; SNAN floating move-out builds quieted/propagated NaN encodings for single, double, and extended formats and uses `_calc_ea_fout` for extended effective-address correction.

`_fpsp_inex` re-emulates opclass 0/2 instructions so the destination FP register contains the correct default result before `_real_inex`. It special-cases long integer sources for `fabs`/`fneg`, handles `fmovecr` through `smovcr`, and uses `fout` for fmove-out defaults.

`_fpsp_fline` distinguishes FP-unimplemented, FPU-disabled, and ordinary F-line stack frames. It also detects a 68060 feature where `fmovecr` with a non-zero effective-address field arrives as F-line illegal; it converts the frame either to FPU-disabled or FP-unimplemented form.

`_fpsp_unimp` handles type-0 FPgen transcendental/unimplemented instructions and type-1 `ftrapcc`, `fdbcc`, and `fscc`. Type-0 loads operands via `_load_fop`, builds a `tbl_trans` index from opcode and source tag, invokes the selected emulation routine, stores results or reinserts fsave exceptions, and handles trace conversion. Type-1 calls `_ftrapcc`, `_fdbcc`, or `_fscc`; may convert the frame to BSUN (`_real_bsun`), TRAP (`_real_trap`), TRACE (`_real_trace`), or normal `_fpsp_done`.

## Dispatch Tables and Math Kernels

`tbl_trans` is a 0x1c0-entry word-offset dispatch table indexed by instruction extension and source tag. It maps transcendental operations and special operand classes to routines such as `ssinh`, `slognp1`, `setoxm1`, `stanh`, `satan`, `sasin`, `satanh`, `ssin`, `stan`, `setox`, `stwotox`, `stentox`, `slogn`, `slog10`, `slog2`, `scosh`, `sacos`, `scos`, `sgetexp`, `sgetman`, `ssincos`, and shared special-result handlers like `src_zero`, `src_inf`, `src_qnan`, `src_snan`, `t_operr`, `t_dz2`, and `ld_*`.

The visible math code includes:

- sine/cosine/sincos kernels using range reduction by `PITBL`, polynomial coefficients `SINA*` and `COSB*`, a slow reduction loop for large arguments (`SREDUCEX`), denormal/tiny paths, and a cross-routine cosine store through `sto_cos`;
- tangent using rational approximation coefficients `TANP*` and `TANQ*`, table-based or loop-based argument reduction, and denormal/tiny passthrough;
- arctangent using an `ATANTBL` table for midrange arguments, separate small and large polynomial paths, and +/- pi/2 saturation for huge inputs;
- arcsine and arccosine built using `satan`, square root identities, direct +/- pi/2 or pi returns at exact endpoints, and invalid-operation generation for out-of-domain inputs;
- exponential and expm1 using 64-entry `EEXPTBL`, split `log2/64` constants, scale/adjscale reconstruction, overflow/underflow helper exits, and small-input polynomial/tiny-denormal handling;
- `sgetexp` and `sgetman`, including denormal normalization through `norm`;
- cosh and the start of sinh, both built on `setox`/`setoxm1` plus scaling for large but not huge arguments.

The requested range ends at line 7887 inside the large-argument branch of `ssinh`, immediately after saving a reduced argument pointer in `%a0`; the rest of `ssinh`, `ssinhd`, and later hyperbolic/logarithm routines are outside this chunk.

## Dependencies

- OS integration is through `_060FPSP_TABLE` offsets. The table must provide real exception handlers, done/trace/trap/access callouts, and instruction/data memory read/write functions.
- FPU-state manipulation depends on 68060 `fsave`, `frestore`, `fmovm`, `fmov`, and exception-frame layout semantics. Many paths assume exact exception vector offsets such as BSUN `0xc0`, INEX `0xc4`, DZ `0xc8`, UNFL `0xcc`, OPERR `0xd0`, OVFL `0xd4`, and SNAN `0xd8`.
- Instruction decode depends on `EXC_OPWORD`, `EXC_EXTWORD`/`EXC_CMDREG`, bit-field extraction (`bfextu`), and format/opclass bits documented in comments.
- This chunk calls helpers defined later in the same file, including `set_tag_x`, `unnorm_fix`, `load_fpn1`, `load_fpn2`, `store_fpreg`, `store_dreg_{b,w,l}`, `fout`, `tbl_unsupp`, `get_packed`, `decbin`, `fmovm_dynamic`, `fmovm_calc_ea`, `fmovm_ctrl`, `_calc_ea_fout`, `_load_fop`, `_ftrapcc`, `_fdbcc`, `_fscc`, `smovcr`, `norm`, `dnrm_lp`, `sto_cos`, `t_catch`, `t_inx2`, `t_pinx2`, `t_extdnrm`, `t_operr`, `t_ovfl`, `t_ovfl2`, `t_unfl2`, `t_minx2`, and many `src_*`/`ld_*` special-result routines.
- `tbl_trans` references math routines not visible in this chunk, including `stanh`, `slogn`, `slognp1`, `slog10`, `slog2`, `satanh`, `stwotox`, `stentox`, and dyadic arithmetic helpers for `fmod`, `frem`, and `fscale`.

## Risks and Invariants

- Stack-frame rewrites are fragile. Many supervisor `-(a7)` and `(a7)+` paths intentionally move exception-frame words and default-result payloads by exact byte offsets. Any change to `LOCAL_SIZE`, `EXC_*` offsets, or result size assumptions can corrupt the return frame.
- The callout stubs assume the `_060FPSP_TABLE-0x80+offset` layout and use PC-relative offsets plus `rtd`. A port must preserve this ABI or rewrite all callout indirection consistently.
- FPU state restoration order matters. Comments repeatedly require restoring FP registers/control registers before `frestore`, because intervening floating-point instructions could retrigger or disturb pending exception state.
- Exception precedence is encoded manually with exception-byte masks and `bfffo`; changing FPSR/FPCR bit definitions would alter behavior across all handlers.
- The code often clears current FPCR/FPSR before emulation to avoid recursive traps, then restores the user's FPCR only for the final operation intended to raise flags. Accidentally moving the restore earlier changes observable exceptions.
- Packed, denormal, and unnormalized paths depend on later helper routines preserving registers and operand pointers as assumed. For example, `fix_skewed_ops` relies on `norm` not changing `%a0`.
- Several exact-overflow/inexact cases deliberately force an overflow frame to make the eventual inexact handler receive the exceptional operand. Simplifying those branches can lose required EXOP state.
- Math kernels use hand-tuned coefficient tables, reduced-precision constants, and final-operation exception capture via `t_*` helpers. Reordering floating-point operations can change both last-operation exception reporting and numerical monotonicity.
- This chunk contains non-ASCII copyright text in comments, but code edits should avoid unrelated encoding churn.

## Unresolved Cross-Chunk References

- `ssinh` is incomplete in this chunk. Lines after 7887 complete its large-argument path and define `ssinhd`.
- `tbl_unsupp`, the main opclass emulation table used by overflow/underflow/unsupported/effective-address/inexact handlers, is not defined until later in the file.
- Core operand helpers (`set_tag_x`, `unnorm_fix`, `norm`, `dnrm_lp`, `load_fpn*`, `store_fpreg`, `_load_fop`, `fout`, `get_packed`, `decbin`) are only referenced here; their definitions and register-clobber contracts must be checked in later chunks.
- Exception/access helper exits such as `facc_out_*`, `t_catch`, `t_inx2`, `t_pinx2`, `t_extdnrm`, `t_operr`, `t_ovfl*`, and `t_unfl*` are referenced but not visible here.
- `tbl_trans` references many later math routines and special-result handlers, so this chunk alone cannot validate the complete unimplemented-instruction dispatch surface.
- The OS-side implementations of the callout table entries are not in this file; integration correctness depends on external code installing compatible offsets and memory-access semantics.


### chunk_c2b3d901d179_0002 lines 7888-16686

# Chunk Research: chunk_c2b3d901d179_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 7888-16686

## Scope and Position

This chunk is a large middle slice of the Motorola 68060 floating-point software package assembly. It starts inside the tail of a preceding `sinh` implementation, then covers many exported transcendental, arithmetic, operand-class dispatch, exception-result, and helper routines. It ends at the beginning of the IEEE-aware `_fdbcc` predicate section, so the decrement/branch completion code and the remaining aware predicates are cross-chunk references.

The code assumes the global FPSP stack/frame layout used throughout `fpsp.S`: `%a6` points at the exception frame/scratch area, `%a0` usually points at the source operand, `%a1` at the destination operand, `STAG(%a6)` and `DTAG(%a6)` classify operands, and `USER_FPSR(%a6)`, `FPCR_ENABLE(%a6)`, and `FPSR_CC(%a6)` hold emulated user-visible state.

## APIs and Entry Points

### Transcendental kernels

This chunk exports normalized and denormalized implementations for:

- `ssinhd`: denormalized sinh, branches to `t_extdnrm`.
- `stanh`, `stanhd`: hyperbolic tangent. `stanh` splits small, usual, large, and huge ranges; `stanhd` returns denormalized input through `t_extdnrm`.
- `slogn`, `slognd`, `slognp1`, `slognp1d`: natural logarithm and log1p. They use polynomial/table methods and special denormalized normalization paths.
- `satanh`, `satanhd`: inverse hyperbolic tangent, implemented via `lognp1` for `|x| < 1`, infinity for `|x| == 1`, and invalid operation for `|x| > 1`.
- `slog10`, `slog10d`, `slog2`, `slog2d`: base-10 and base-2 log wrappers around the natural-log kernels. `slog2` has a power-of-two fast path.
- `stwotox`, `stwotoxd`, `stentox`, `stentoxd`: `2**x` and `10**x`, using argument reduction to table entries for `2**(j/64)` plus polynomial `exp(r)`.
- `smovcr`: ROM constant load/rounding by offset in `%d1`.
- `sscale`: FPU scale operation.
- `smod`, `srem`: floating-point modulo and IEEE remainder.

These kernels rely on constants and coefficient tables defined in this chunk, including log polynomial coefficients, `LOGTBL`, inverse log constants, exponential coefficients, `TEXPTBL`, ROM constant result tables for `smovcr`, and small helper constants such as `qnan`, `Scale`, and `ppiby2/mpiby2`.

### Transcendental exception and constant helpers

The chunk exports a support layer used by the transcendental kernels and operand dispatch:

- `t_dz`, `t_dz2`, `t_operr`: synthesize divide-by-zero infinity or invalid-operation QNaN results and set `USER_FPSR`.
- `t_resdnrm`, `t_extdnrm`: return extended denormalized results and optionally create EXOP in `%fp1` when underflow/inexact is enabled.
- `t_unfl`, `t_unfl2`, `t_ovfl_sc`, `t_ovfl`, `t_ovfl2`: default underflow/overflow result generation, with sign handling and EXOP creation.
- `t_catch`, `t_catch2`: use `fsave` to detect a final hardware underflow/overflow/unsupported exception and route into `fgen_except`; otherwise merge hardware FPSR into `USER_FPSR`.
- `t_inx2`, `t_pinx2`, `t_minx2`: set inexact and condition-code results.
- `src_zero`, `dst_zero`, `ld_pzero`, `ld_mzero`, `src_inf`, `dst_inf`, `ld_pinf`, `ld_minf`, `src_one`, `ld_pone`, `ld_mone`, `spi_2`, `ld_ppi2`, `ld_mpi2`, `szr_inf`, `sopr_inf`, `setoxm1i`: common signed zero/infinity/one/pi-over-two result helpers.
- `ssincosz`, `ssincosi`, `ssincosqnan`, `ssincossnan`, `sto_cos`: special `fsincos` support, including storing the cosine half into the destination FP register selected by `EXC_CMDREG`.

### Operand-class dispatch

This chunk contains the decoded operation entry points for many unsupported FPU operations:

- Monadic/transcendental dispatchers: `fsinh`, `flognp1`, `fetoxm1`, `ftanh`, `fatan`, `fasin`, `fatanh`, `fsine`, `ftan`, `fetox`, `ftwotox`, `ftentox`, `flogn`, `flog10`, `flog2`, `fcosh`, `facos`, `fcos`, `fgetexp`, `fgetman`, `fsincos`.
- Dyadic dispatchers: `fmod`, `frem`, `fscale`.
- Special dyadic source/destination type handlers: `smod_sdnrm`, `smod_snorm`, `smod_szero`, `smod_sinf`, `srem_snorm`, `srem_sdnrm`, `srem_szero`, `srem_sinf`, `sscale_snorm`, `sscale_sdnrm`, `sscale_szero`, `sscale_sinf`, `sop_sqnan`, `sop_ssnan`, `dst_snan`, `dst_qnan`, `src_snan`, `src_qnan`.

Most of these dispatchers read `STAG(%a6)` and/or `DTAG(%a6)`, compare against `ZERO`, `INF`, `DENORM`, `QNAN`, and `SNAN`, then branch either to the normalized kernel, a denormalized kernel, a fixed-result helper, or a NaN/operand-error helper.

### Core arithmetic emulation

The chunk exports software emulation for FPU operations, including single/double precision variants:

- Move: `fin`, `fsin`, `fdin`.
- Multiply: `fmul`, `fsmul`, `fdmul`.
- Divide: `fdiv`, `fsdiv`, `fddiv`.
- Negate/absolute: `fneg`, `fsneg`, `fdneg`, `fabs`, `fsabs`, `fdabs`.
- Test/integer conversion: `ftst`, `fint`, `fintrz`.
- Compare: `fcmp`.
- Single-precision operation forms: `fsglmul`, `fsgldiv`.
- Add/subtract: `fadd`, `fsadd`, `fdadd`, `fsub`, `fssub`, `fdsub`.
- Square root: `fsqrt`, `fssqrt`, `fdsqrt`.

These routines use hardware FP instructions after pre-scaling operands into safe exponent ranges, then reconstruct the original exponent or synthesize the proper exception result.

### Scaling and NaN/error helpers

The lower part exports shared arithmetic helpers:

- `addsub_scaler2`: copies source/destination to `FP_SCR0/FP_SCR1`, scales the larger exponent to a safe exponent, and returns the scale amount.
- `scale_to_zero_src`, `scale_to_zero_dst`: set the scratch operand exponent to `0x3fff`, normalize denormals through `norm`, and return the scaling delta.
- `scale_sqrt`: chooses `0x3ffe` or `0x3fff` as the safe exponent based on parity for square-root scaling.
- `res_qnan`, `res_snan`, `res_qnan_1op`, `res_snan_1op`: select source or destination NaN, quiet SNANs by setting bit 6 in the mantissa high word, and set `USER_FPSR` NaN/SNAN/AIOP/negative bits.
- `res_operr`: returns the default QNaN for operand-error cases.

### `_fdbcc` partial implementation

The chunk starts `_fdbcc`, saves the displacement in `L_SCR1(%a6)`, installs stacked condition codes into the real `%fpsr`, dispatches through `tbl_fdbcc`, and implements all nonaware and miscellaneous predicates through `fdbcc_sneq`. The aware-test section begins at the final lines but is not present in this chunk.

## Control Flow

The transcendental functions use range classification followed by branches to polynomial or table-reconstruction paths. For example, `stanh` stores the input sign in `SGN`, compares `|x|` to thresholds, uses `setoxm1` for the usual expm1 formulation, calls `setox` for larger finite values, and routes huge or denormalized results through constant/denormal helpers. `slogn` and `slognp1` share re-entry labels (`LP1CONT1`, `LP1CONT2`) so `log1p` can reuse log polynomial reconstruction after setting up `k`, `Y-F`, and the reciprocal table address. `stwotox` and `stentox` both fall into `expr`, which reconstructs `2**M * 2**(j/64) * exp(r)` from table factors and a polynomial.

`smod`/`srem` implement an integer-like normalized mantissa loop. They strip operand signs, normalize denormals with bit scanning, compute exponent difference `L`, iterate subtract/double steps to build quotient bits, then post-process modulo versus IEEE remainder tie cases. The quotient byte is stored in `FPSR_QBYTE(%a6)`, and final rounding/underflow is caught by `t_catch2`.

Arithmetic emulation follows a repeated template:

1. Build an operand-type index from `DTAG << 3 | STAG` and dispatch special cases via a local 48-entry table.
2. Copy source/destination operands into scratch slots.
3. Scale exponents with `scale_to_zero_src`, `scale_to_zero_dst`, `addsub_scaler2`, or `scale_sqrt`.
4. Execute the matching hardware FP instruction under `L_SCR3` FPCR with `%fpsr` cleared.
5. Merge hardware status into `USER_FPSR`.
6. Compare reconstructed exponent against precision-specific overflow/underflow thresholds.
7. For normal results, insert the original-scale exponent and return `%fp0`.
8. For exceptional results, use `unf_res`, `unf_res4`, or `ovf_res`; if enabled by `FPCR_ENABLE`, also create EXOP in `%fp1` with a `0x6000` bias adjustment.

`fgen_except` is the bridge from a caught final hardware exception back into these arithmetic routines. It classifies unsupported data as `DENORM`, writes `%fp0` into `FP_DST(%a6)`, points `%a0` at the fsave source operand and `%a1` at `FP_DST`, and calls `fmul`, `fadd`, or `fin` based on the last-op code in `%d1`.

`_fdbcc` dispatches predicates to routines that use matching `fb*` instructions against a staged `%fpsr`. True predicates generally return without changing the counter. False predicates branch to `fdbcc_false`, which is outside this chunk. Predicates that can observe NaN set `bsun_mask|aiop_mask` in `USER_FPSR(%a6)` and branch to `fdbcc_bsun` if the BSUN enable bit is set.

## State and Data

Important mutable state visible in this chunk:

- `%fp0`: primary result for nearly all entry points.
- `%fp1`: EXOP result or secondary/cosine result for selected routines.
- `%a0`, `%a1`: source/destination operand pointers; several helpers temporarily repoint them to `FP_SCR0`, `FP_SCR1`, or stack/constant data.
- `L_SCR1`, `L_SCR2`, `L_SCR3`: local scratch for adjustment exponents, signs, saved round mode/precision, quotient/sign flags, and fdbcc displacement.
- `FP_SCR0`, `FP_SCR1`: scratch extended-precision operands used for scaled source/destination copies and EXOP construction.
- `USER_FPSR(%a6)`: accumulated exception and condition-code state, updated with masks such as `unfinx_mask`, `ovfl_inx_mask`, `opnan_mask`, `dzinf_mask`, `nan_mask`, `snan_mask`, and `bsun_mask`.
- `FPSR_CC(%a6)`: condition-code byte updated by fixed-result helpers, arithmetic results, compare/test paths, and `_fdbcc` predicate checks.
- `FPSR_QBYTE(%a6)`: quotient byte set by `smod`/`srem`.
- `FPCR_ENABLE(%a6)`: controls whether overflow/underflow/inexact/BSUN produce enabled exceptional operands or branch to exception paths.
- `STAG(%a6)`, `DTAG(%a6)`: operand classifications that drive dispatch tables and denormal-specific scaling.
- `EXC_CMDREG(%a6)`: decoded command register; used by `sto_cos` to choose the cosine destination FP register and by `_fdbcc` to choose the predicate.

The code temporarily changes the real `%fpcr` and `%fpsr` to execute hardware operations safely. Most paths explicitly clear `%fpcr` afterward and OR saved hardware `%fpsr` bits into `USER_FPSR`; any missed clear would leak state into later emulation.

## Dependencies

Internal dependencies defined in this chunk include the polynomial/constant tables, operand dispatch tables, arithmetic dispatch tables, NaN helpers, result helpers, and scaling helpers. Cross-routine dependencies within the chunk are dense: `fsglmul` reuses `fmul_zero`, `fmul_inf_src`, and `fmul_inf_dst`; `fsgldiv` reuses `fdiv_zero_load`, `fdiv_inf_load`, and `fdiv_inf_dst`; most arithmetic routines call `unf_res`, `unf_res4`, `ovf_res`, `norm`, and the NaN/error helpers.

Unresolved external or cross-chunk references visible in this chunk:

- Earlier transcendental kernels and denormalized forms: `ssinh`, `ssin`, `ssind`, `scos`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `scosh`, `scoshd`, `setoxm1`, `setoxm1d`, `setox`, `setoxd`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`.
- Shared result/scaling helpers not defined in this line range: `norm`, `ovf_res`, `unf_res`, `unf_res4`.
- Register-access helpers for `_fdbcc`: `fetch_dreg`, `store_dreg_l`, and the actual `fdbcc_false` / `fdbcc_bsun` implementations.
- Remaining `_fdbcc` IEEE-aware predicate routines named in `tbl_fdbcc`: `fdbcc_ogt`, `fdbcc_oge`, `fdbcc_olt`, `fdbcc_ole`, `fdbcc_ogl`, `fdbcc_or`, `fdbcc_un`, `fdbcc_ueq`, `fdbcc_ugt`, `fdbcc_uge`, `fdbcc_ult`, `fdbcc_ule`.
- Assembler/layout macros and symbols: `LOCAL_*`, `SRC_*`, `DST_*`, `FP_SRC`, `FP_DST`, `FP_SCR*`, `FTEMP_EX`, `EXC_FP*`, masks, tag constants, operation constants, rounding-mode constants, `mantissalen`, `swbeg`, and `global`.

## Risks and Edge Cases

- The chunk begins and ends mid-logical flow. The `ssinhd` entry follows code from a prior `sinh` path, and `_fdbcc` is incomplete at the end of the chunk.
- Many routines depend on exact Motorola 68k FPSP frame offsets and condition-code bit meanings. Small layout or mask mistakes would silently corrupt exception status.
- Arithmetic paths deliberately execute hardware FP operations with temporary `%fpcr` and `%fpsr`; incorrect restoration or missing status merge can leak host FPU state or drop user-visible exception bits.
- Overflow/underflow boundary cases are intricate. Several paths rerun operations with round-to-zero to distinguish a true underflow from a rounded-up minimum-normal result, and the comparisons differ by operation and precision.
- Denormal handling is fragile. Helpers often force the integer bit, normalize mantissas, or apply `0x6000` EXOP bias adjustments; these assumptions must match `norm` and the exception-frame format.
- `smod`/`srem` use integer registers and manual quotient construction; the tie-to-even and quotient-byte behavior depends on preserving `%d3`, `SignX`, `SignQ`, and `Sc_Flag`.
- NaN handling differs by operation. `fcmp` explicitly clears the negative condition bit after `res_qnan`/`res_snan`, unlike general result helpers.
- `sto_cos` writes to either saved exception-frame FP registers or live `%fp2`-`%fp7`, depending on destination number. This is a side-effectful path that depends on correct decoded command bits.
- `_fdbcc` sets BSUN/AIOP for selected NaN predicate outcomes and may branch to missing `fdbcc_bsun`. Correct behavior depends on later chunk code completing enabled-exception and counter-update logic.

## Unresolved Cross-Chunk Questions

- How do earlier decoder routines initialize `STAG`, `DTAG`, `FP_SRC`, `FP_DST`, `%a0`, `%a1`, `%d0`, and `%a6` before entering the dispatchers in this chunk?
- Do `unf_res`, `unf_res4`, `ovf_res`, and `norm` preserve all registers expected by the callers here, especially `%d0`, `%d1`, `%d2`, `%a0`, and scratch memory?
- Where is `tbl_unsupp` consumed, and what validation ensures command-extension bits never index reserved table entries that point back to `tbl_unsupp`?
- How do the remaining `_fdbcc` aware predicates and `fdbcc_false` update the data register counter and stacked PC, and how do they signal `SPCOND_FLG` for enabled BSUN?
- Are assembler macro definitions for `swbeg`, `global`, and the `set` aliases consistent across all supported toolchains for the Linux m68k build?


### chunk_ed23914c7528_0003 lines 16687-24785

# Chunk Research: chunk_ed23914c7528_0003

Source: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 16687-24785

## Scope

This chunk is a large middle section of the 68060 FPSP assembly source. It starts inside the condition-code emulation area, covers the tail of `fdbcc`, all of `_ftrapcc` and `_fscc`, dynamic `fmovm` emulation and effective-address calculation, operand load/store conversion paths, register helpers, denormalization/rounding/type-tag helpers, packed decimal conversion helpers, and the data-access-error exit path. It ends inside the `restore` helper after the predecrement/postincrement address-register repair logic.

## APIs and Entry Points

- `_ftrapcc`: dispatches `ftrapcc` predicates through `tbl_ftrapcc`, using stacked `EXC_CMDREG` and `FPSR_CC`. It sets `SPCOND_FLG` to `ftrapcc_flg` when the predicate traps, or `fbsun_flg` when an enabled BSUN must be delivered.
- `_fscc`: dispatches `fscc` predicates through `tbl_fscc`, computes a byte result in `d0` (`0x00` false or `0xff` true), then stores it to a data register or memory. It can set BSUN/AIOP in `USER_FPSR` and route enabled BSUN through `SPCOND_FLG`.
- `fmovm_dynamic`: emulates dynamic-mask `fmovm.x Dn,<ea>` and `<ea>,Dn`. It fetches the mask from a data register, uses `tbl_fmovm_size` and `tbl_fmovm_convert`, computes EA with `fmovm_calc_ea`, transfers selected FP registers, and has special return semantics for supervisor `fmovm.x Dn,-(a7)`.
- `fmovm_calc_ea`: private/exported effective-address calculator for dynamic `fmovm`, including register indirect, postincrement, predecrement, displacement, indexed, absolute, PC-relative, and memory-indirect forms.
- `fmovm_ctrl`: handles immediate `fmovem.l #<data>, {FPCR,FPSR,FPIAR}` control-register loads from instruction memory.
- `_dcalc_ea`: adjusts stacked effective addresses for regular unimplemented FP/data paths, especially immediate, postincrement, predecrement, extended, and packed operands.
- `_calc_ea_fout`: fixes effective address and address-register state for opclass-3 extended/packed move-outs.
- `_load_fop`: loads source and optional destination operands for unimplemented FP instructions into `FP_SRC` and `FP_DST`, with type tagging and unnormalized operand repair.
- `fout`: stores an extended/internal FP operand to byte, word, long, single, double, extended, or packed destination format, including rounding, overflow/underflow default results, and access-error routing.
- `fetch_dreg`, `store_dreg_l`, `store_dreg_w`, `store_dreg_b`: integer register-file helpers for stacked `d0/d1/a0/a1/a6/a7` and live `d2-d7/a2-a5`.
- `inc_areg`, `dec_areg`: address-register update helpers for postincrement/predecrement modes, including A7 byte-size alignment behavior and `mia7_flg`/`mda7_flg`.
- `load_fpn1`, `load_fpn2`, `store_fpreg`: FP register-file helpers mapping FP0-FP7 between stacked/live FPU state and `FP_SRC`/`FP_DST`.
- `_denorm`, `dnrm_lp`, `_round`, `norm`, `unnorm_fix`, `set_tag_x`, `set_tag_d`, `set_tag_s`, `unf_res`, `unf_res4`, `ovf_res`, `ovf_res2`: shared numeric helpers for denormalization, rounding, normalization, type classification, and default exception results.
- `get_packed`, `decbin`, `bindec`, `binstr`: packed BCD input/output conversion helpers and tables (`PTENRN`, `PTENRP`, `PTENRM`).
- `facc_in_*`, `facc_out_*`, `facc_finish`, `restore`: data-access-error conversion exits that restore side effects and reshape the current FP exception frame into an access-error frame before branching to `_real_access`.

## Control Flow

The opening `fdbcc_*` predicate tail uses real `fb*` branches against the temporary FPSR condition codes. False predicates enter `fdbcc_false`, decrement the selected count data register via `fetch_dreg`/`store_dreg_l`, and either fall through when the counter reaches `-1` or update `EXC_PC` from `USER_FPIAR + displacement + 4`. Enabled BSUN only records `fbsun_flg`.

`_ftrapcc` and `_fscc` share the same predicate-dispatch shape: load stacked condition codes into `%fpsr`, jump through a 32-entry predicate table, and let each predicate block handle IEEE-aware vs IEEE-nonaware BSUN behavior. Nonaware tests inspect `nan_bit` in `FPSR_CC`, set `bsun_mask + aiop_mask` in `USER_FPSR`, then either return, trap/store, or set `fbsun_flg` depending on `FPCR_ENABLE`.

`_fscc` converges at `fscc_done`, where the computed byte result is stored. Data-register mode calls `store_dreg_b`; memory mode uses `EXC_EA` with `_dmem_write_byte`; postincrement and predecrement modes update address registers only after a successful write. Write failures branch through `fscc_err` to the shared access-error finish path.

`fmovm_dynamic` first computes the byte count from the dynamic register mask, calls `fmovm_calc_ea` even for zero masks to consume extension words and update EA state, then splits into move-out or move-in. Move-out builds a temporary supervisor stack buffer of selected FP registers and copies it to user memory with `_dmem_write`; move-in reads user memory into the stack and loads selected FP registers. Access failures restore address-register side effects before going to instruction/data access handlers.

`fmovm_calc_ea` is table-driven over the low six opcode EA bits. Simple `(An)`, `(An)+`, and `-(An)` cases directly read/update the saved or live address register. Displacement, absolute, and PC-relative forms read extension words through `_imem_read_word`/`_imem_read_long`. Indexed and memory-indirect forms parse full extension-word fields, optionally suppress base/index, read base/outer displacements, and may dereference intermediate addresses with `_dmem_read_long`.

`_load_fop` branches by opclass: register-to-register paths load FP register operands and classify them; memory-to-register paths compute the EA according to source format and fetch integer/single/double/extended/packed operands. Integer and simple finite operands are converted with FPU moves; denormals and SNANs have explicit bit-level conversions to extended internal form.

`fout` dispatches by destination format. Byte/word/long use hardware FPU conversion under caller-supplied rounding mode and store to Dn or memory. Single/double paths pre-check exponent ranges for underflow/overflow, use `unf_res`/`ovf_res` plus `dst_sgl`/`dst_dbl` for default results, and emit EXOP in `fp1` when enabled exceptions require it. Extended and packed paths repair EA with `_calc_ea_fout`, handle supervisor `-(a7)` through `_mem_write2`, and use `bindec` for packed-normal output.

The trailing access-error exits call `restore` with the operand size, set format-specific FSLW values in `EXC_VOFF`, rebuild the stack frame in `facc_finish`, restore saved FP/integer state, set the supervisor transaction modifier bit when needed, and branch to `_real_access`.

## State and Data

- `%a6` is the central exception-frame/work-area base. This chunk reads and writes `EXC_*`, `USER_FPCR`, `USER_FPSR`, `USER_FPIAR`, `FPSR_CC`, `FPSR_EXCEPT`, `FPSR_AEXCEPT`, `FPCR_ENABLE`, `FP_SRC`, `FP_DST`, `FP_SCR0`, `FP_SCR1`, `L_SCR*`, `STAG`, `DTAG`, and `SPCOND_FLG`.
- `SPCOND_FLG` carries cross-routine side-band state: `fbsun_flg`, `ftrapcc_flg`, `immed_flg`, `mia7_flg`, and `mda7_flg`.
- `EXC_EXTWPTR` is advanced while consuming extension/immediate data. Several paths increment it before memory reads and rely on access-error handlers to interpret the partially consumed instruction stream correctly.
- Live CPU registers are part of the emulated user state. `d0/d1/a0/a1/a6/a7` are stack-backed; `d2-d7/a2-a5` are live. Helper tables hide this split but make register index correctness critical.
- FP0/FP1 are scratch FPU registers for conversion and EXOP return. FP0/FP1 are restored in `facc_finish` from `EXC_FPREGS` before leaving through `_real_access`.
- Static tables encode condition dispatch, `fmovm` byte counts, predecrement mask reversal, overflow default results/ccodes, decimal powers of ten, and packed-decimal rounding-mode selection.

## Dependencies

Visible internal dependencies include `fetch_dreg`, `store_dreg_*`, `inc_areg`, `dec_areg`, `load_fpn*`, `store_fpreg`, `_dcalc_ea`, `_calc_ea_fout`, `set_tag_*`, `norm`, `unnorm_fix`, `_denorm`, `_round`, `unf_res`, `ovf_res`, `dst_sgl`, `dst_dbl`, `get_packed`, `decbin`, `bindec`, `binstr`, `restore`, and `facc_finish`.

External or cross-chunk references visible here include `_imem_read`, `_imem_read_word`, `_imem_read_long`, `_dmem_read`, `_dmem_read_byte`, `_dmem_read_word`, `_dmem_read_long`, `_dmem_write`, `_dmem_write_byte`, `_dmem_write_word`, `_dmem_write_long`, `_mem_write2`, `iea_iacc`, `iea_dacc`, `funimp_iacc`, `_real_access`, and arithmetic helpers such as `sintd0` referenced in comments for `bindec`.

This chunk also relies on many constants and frame offsets defined outside the chunk: `EXC_*`, `USER_*`, `FP_*`, `L_SCR*`, tag values (`NORM`, `ZERO`, `DENORM`, `UNNORM`, `INF`, `QNAN`, `SNAN`), exception masks/bits (`bsun_mask`, `aiop_mask`, `inex2_bit`, `unfl_bit`, `ovfinx_mask`, etc.), rounding modes, precision thresholds, and packed-decimal flags.

## Risks and Edge Cases

- Predicate emulation depends on loading only condition-code bits into `%fpsr`; any stale FPSR bits or incorrect `FPSR_CC` layout would change `fb*` predicate outcomes.
- BSUN behavior is split between setting sticky exception bits and deferring enabled exception handling through `SPCOND_FLG`. Callers must honor `fbsun_flg` and `ftrapcc_flg`; otherwise trap/BSUN delivery will be lost.
- Multiple EA routines update address registers before memory access and depend on `restore` for access-error rollback. Incorrect `SPCOND_FLG`, size, or mode decoding can leave postincrement/predecrement side effects visible after a fault.
- A7 is special-cased for byte increments/decrements and supervisor `-(a7)` write-outs. These paths are sensitive because writing to the active stack could corrupt the exception frame; `_mem_write2` and special early returns must be coordinated with callers outside this chunk.
- `fmovm_calc_ea` has table entries that point back to the table for invalid modes; if an invalid mode reaches it, control would jump into table data rather than a structured error path.
- `fmovm_data_in` allocates a temporary buffer on the supervisor stack and relies on balanced stack cleanup across success and fault paths; the `fmovm_in_err` branch occurs before popping the saved mask, so its stack shape is an important cross-check.
- Single/double/packed conversions are heavy on bitfield extraction and manually maintained guard/round/sticky bits. Off-by-one exponent thresholds or sticky-bit handling would affect IEEE exception flags and rounded results.
- `bindec` comments note that `bindec` currently scrambles `FP_SRC` for denorm inputs; `fout_pack` explicitly accepts that behavior. This is an intentional but fragile local contract.
- `decbin` and `bindec` temporarily alter `%fpcr`/`%fpsr`; cleanup paths must clear or restore them. Any early exit added later would need matching cleanup.
- Access-error frame construction in `facc_finish` rewrites stack words by fixed offsets after `unlk %a6`; it assumes the exact incoming frame layout from the unimplemented FP handler.

## Unresolved Cross-Chunk References

- The callers that interpret `SPCOND_FLG` values (`fbsun_flg`, `ftrapcc_flg`, `mia7_flg`, `mda7_flg`, `immed_flg`) are outside this chunk and determine final exception-frame repair.
- Memory-access helper contracts are outside this chunk: exact return convention in `d1`, how `a0/a1/d0` are consumed, and how `_mem_write2` avoids supervisor-stack corruption.
- Instruction-access handlers `iea_iacc`, `iea_dacc`, `funimp_iacc`, and `_real_access` are outside this range; this chunk prepares FSLW/EA/PC state but does not show final OS handoff.
- Constants for frame offsets, tags, rounding modes, thresholds, and exception masks are defined elsewhere and are required to validate bit positions used by `bfextu`, `bfins`, `btst`, and `ori`.
- Earlier parts of `fdbcc` and later routines after `restore` are not in this chunk; the full condition-dispatch setup and any additional access-error repair logic need adjacent chunk reports.

