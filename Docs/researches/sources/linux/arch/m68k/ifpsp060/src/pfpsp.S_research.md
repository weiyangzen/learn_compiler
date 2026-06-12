# Research: sources/linux/arch/m68k/ifpsp060/src/pfpsp.S

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_da3180359c6d_0001: lines 1-8269
- chunk_1c732a10d338_0002: lines 8270-14745

## Synthesized Findings

### chunk_da3180359c6d_0001 lines 1-8269

# Chunk Research: chunk_da3180359c6d_0001

Source path: `sources/linux/arch/m68k/ifpsp060/src/pfpsp.S`
Line range: 1-8269

## Scope And Role

This chunk is the first 8269 lines of Motorola's MC68060 packed/reduced floating-point software package assembly. It defines the FPSP entry branch table, OS callout stubs, local exception-frame layout, most floating-point exception handlers, effective-address helpers, dynamic `fmovm` support, shared normalization/rounding/result helpers, the complete `fout` move-out helper, and the beginning of multiply emulation. It is not a standalone source slice: many routines called here are implemented later in the same file, and the final visible routine (`fmul`) is cut mid-underflow-enabled path.

The package assumes a Motorola 68k assembler dialect using `set`, `global`, `short`, `long`, `byte`, `swbeg`, `fmovm`, `fsave`, `frestore`, bitfield instructions, and 68060-specific processor-control access. It is tightly coupled to MC68060 floating-point exception stack frames and to operating-system glue routines reached through `_060FPSP_TABLE`.

## APIs And Entry Points

### FPSP Table And OS Callout Stubs

- `_060FPSP_TABLE` is the public branch table used by linkers or OS integration code. In this chunk it branches to `_fpsp_snan`, `_fpsp_operr`, `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_dz`, `_fpsp_inex`, `_fpsp_fline`, `_fpsp_unsupp`, and `_fpsp_effadd`.
- `_fpsp_done`, `_real_ovfl`, `_real_unfl`, `_real_inex`, `_real_bsun`, `_real_operr`, `_real_snan`, `_real_dz`, `_real_fline`, `_real_fpu_disabled`, `_real_trap`, `_real_trace`, and `_real_access` are callout stubs. Each saves `%d0`, loads an offset from `_060FPSP_TABLE - 0x80 + _off_*`, pushes a computed PC-relative destination, restores `%d0`, and returns with `rtd &0x4`.
- `_imem_read`, `_dmem_read`, `_dmem_write`, `_imem_read_word`, `_imem_read_long`, `_dmem_read_byte`, `_dmem_read_word`, `_dmem_read_long`, `_dmem_write_byte`, `_dmem_write_word`, and `_dmem_write_long` use the same table-offset trampoline pattern. The FPSP code treats these as OS memory-access services; failed accesses are reported through `%d1`.

### Exception Handlers Defined In This Chunk

- `_fpsp_ovfl`: handles FP overflow exceptions. It saves FPU state, reads the faulting instruction from `USER_FPIAR`, fixes/tag operands, dispatches to an emulation routine through `tbl_unsupp`, stores the default result, and either exits through `_fpsp_done` or rebuilds FPU exception state and branches to `_real_ovfl` or `_real_inex`. Opclass-3 move-out cases go through `fout` and may convert a trace frame to `_real_trace`.
- `_fpsp_unfl`: mirrors `_fpsp_ovfl` for underflow, with extra checks for a documented 060 multiplier false-underflow case. It only raises `_real_unfl` or `_real_inex` if emulation confirms the relevant FPSR exception bits.
- `_fpsp_unsupp`: handles FP unimplemented data type exceptions. It separates opclass 0/2 arithmetic, opclass-3 move-out, packed input, and packed output cases. It emulates through `tbl_unsupp` or `fout`, updates user/supervisor stack pointers for `a7` addressing modes, chooses the highest-priority enabled exception, and routes to `_real_snan`, `_real_operr`, `_real_ovfl`, `_real_unfl`, `_real_inex`, `_real_trace`, or `_fpsp_done`.
- `_fpsp_effadd`: handles unimplemented effective-address exceptions. It first detects FPU-disabled cases via `%pcr` and fabricates a line-F/FPU-disabled frame. Otherwise it emulates immediate `f<op>.x/.p`, dynamic data `fmovm`, and control-register `fmovm`, including instruction/data access-error frame conversion.
- `_fpsp_operr`: fixes skewed source operands before calling `_real_operr`; for integer move-out operand errors it writes the required default integer result to Dn or memory before the real handler.
- `_fpsp_snan`: fixes skewed source operands before calling `_real_snan`; for move-out SNAN cases it constructs and stores default byte/word/long/single/double/extended results before dispatching.
- `_fpsp_inex`: emulates instructions that reached enabled inexact so the destination FP register or move-out destination gets the default result before `_real_inex`. `fmovcr` is referenced via `smovcr`, but the visible reduced build stubs `smovcr` as an infinite self-branch.
- `_fpsp_dz`: fixes skewed source operands and calls `_real_dz`.
- `_fpsp_fline`: distinguishes FPU-disabled line-F frames from other line-F emulator cases and branches to `_real_fpu_disabled` or `_real_fline`.

### Shared Helpers Exported In This Chunk

- `fix_skewed_ops`: repairs 060 "skewed" single/double opclass-2 source representations for denormals, zeros, infinities, and NaNs by normalizing/retagging extended-format stack operands.
- `funimp_skew`: performs the reverse skewing when stuffing single/double source operands back into an fsave frame for enabled unimplemented-data exceptions.
- `_mem_write2`: delegates to `_dmem_write` unless supervisor `-(a7)` handling requires deferring the stack write into `FP_DST`.
- `_dcalc_ea`: corrects stacked effective addresses for predecrement, postincrement, and immediate data in FP unimplemented instruction frames.
- `_calc_ea_fout`: corrects effective address and address register state for opclass-3 extended/packed move-out, including `SPCOND_FLG` for `(a7)+` and `-(a7)`.
- `fmovm_dynamic`: emulates dynamic `fmovm.x` memory/register moves using a Dn bit mask, including memory reads/writes and access-error repair.
- `fmovm_calc_ea`: computes effective addresses for `fmovm_dynamic`, supporting register indirect, postincrement, predecrement, displacement, index, absolute, PC-relative, and memory-indirect forms.
- `fmovm_ctrl`: loads immediate FPCR/FPSR/FPIAR values for control-register `fmovem.l`.
- `addsub_scaler2`, `scale_to_zero_src`, `scale_to_zero_dst`, and `scale_sqrt`: scale operands to avoid hardware overflow/underflow while a software emulation routine computes a result.
- `res_qnan`, `res_snan`, `res_qnan_1op`, `res_snan_1op`, and `res_operr`: create default NaN/operand-error results and set FPSR exception/accrued bits.
- `_denorm` and `dnrm_lp`: denormalize extended-format operands against precision thresholds while preserving guard/round/sticky bits.
- `_round`: rounds an internal extended operand according to precision and mode, including `RN`, `RZ`, `RM`, and `RP`, and sets inexact status when GRS bits are nonzero.
- `norm` and `unnorm_fix`: normalize mantissas and convert unnormalized extended values into `NORM`, `DENORM`, or `ZERO`.
- `set_tag_x`, `set_tag_d`, and `set_tag_s`: classify extended, double, and single operands as `NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`, or `UNNORM`.
- `unf_res`, `unf_res4`, `ovf_res`, and `ovf_res2`: synthesize default underflow/overflow results and exception operands.
- `fout`: dispatches FP register-to-memory/data-register move-out conversions for byte, word, long, single, double, extended, and packed destination formats.
- `dst_dbl` and `dst_sgl`: convert internal extended values to double or single bit patterns without doing rounding themselves.
- `fsmul`, `fdmul`, and `fmul`: begin multiply emulation. The chunk includes normal, overflow, may-overflow, and part of underflow handling.

## Data Layout And Constants

- `LOCAL_SIZE` is 192 bytes; handlers use `link.w %a6,&-LOCAL_SIZE` and a negative local frame rooted at `LV`.
- Exception-frame offsets include `EXC_SR`, `EXC_PC`, `EXC_VOFF`, `EXC_EA`, saved address/data register blocks, and saved FP registers `EXC_FP0..EXC_FP2`.
- Local FP work areas are `FP_SRC`, `FP_DST`, `FP_SCR0`, and `FP_SCR1`, each with exponent/sign/high/low fields. `USER_FPCR`, `USER_FPSR`, and `USER_FPIAR` shadow user control registers.
- `FPSR_CC`, `FPSR_EXCEPT`, and `FPSR_AEXCEPT` are manipulated directly with masks such as `ovfl_mask`, `unfl_mask`, `inex2_mask`, `aovfl_mask`, `aunfl_mask`, and `ainex_mask`.
- `STAG` and `DTAG` hold operand type classifications. `SPCOND_FLG` records stack-sensitive modes: `ftrapcc_flg`, `fbsun_flg`, `(a7)+`, `-(a7)`, `fmovm`, and immediate data.
- Precision/range constants include `SGL_LO`, `SGL_HI`, `DBL_LO`, `DBL_HI`, `EXT_LO`, `EXT_HI`, `EXT_BIAS`, `SGL_BIAS`, and `DBL_BIAS`.
- `T1`, `T2`, `PI`, `PIBY2`, and `TWOBYPI` are transcendental constants present in this reduced packed FPSP source, though this chunk's `tbl_unsupp` routes transcendental operation slots back to the table rather than to real implementations.
- `tbl_unsupp` maps operation extension codes to visible or later arithmetic emulators. In this chunk it includes moves, integer rounding, square root, abs/neg, divide/add/multiply/subtract, compare/test, and single/double variants. Most transcendental entries are self-referential placeholders.

## Control Flow

### Common Handler Prologue/Epilogue

Most FP exception handlers follow a common sequence:

1. Allocate the local frame with `link`.
2. Save the FPU busy frame into `FP_SRC` using `fsave`.
3. Save `%d0-%d1/%a0-%a1`, FPCR/FPSR/FPIAR, and FP0/FP1.
4. Read the faulting instruction words through `_imem_read_long`.
5. Decode opclass, source format, destination format, extension bits, and addressing mode from `EXC_OPWORD`/`EXC_CMDREG`.
6. Repair or classify operands, then emulate the operation or move-out.
7. Restore saved registers and either finish with `_fpsp_done` or restore an exception operand into the FPU with `frestore` and branch to the relevant OS callout.

Trace handling rewrites the current exception frame into a trace frame by updating frame format/vector offset and current PC, then dispatches to `_real_trace`.

### Exception Priority And Forced Inexact

The unimplemented-data and effective-address paths compute enabled-and-raised exceptions with:

- `mov.b FPCR_ENABLE(%a6),%d0`
- `and.b FPSR_EXCEPT(%a6),%d0`
- `bfffo %d0{&24:&8},%d0`

The resulting priority order follows the comments: BSUN, SNAN, OPERR, OVFL, UNFL, DZ, INEX2, INEX1. Several paths force an overflow/underflow exception frame when the enabled exception is inexact but a disabled overflow/underflow produced the exceptional operand needed by the OS handler.

### Move-Out Handling

`fout` dispatches by destination format:

- Byte/word/long: use the hardware `fmov.{b,w,l}` under controlled FPCR for normalized values, or manufacture a smallest-single denormal input for denormals. Results are written to Dn via `store_dreg_*` or to memory via `_dmem_write_*`.
- Extended: zeroes the reserved word, fixes `-(An)`/`(An)+` effective address state, writes 12 bytes, and creates an underflow EXOP for denormal extended outputs when needed.
- Single/double: check exponent range before performing hardware conversion. Underflow paths call `unf_res` then `dst_sgl`/`dst_dbl`; overflow paths call `ovf_res`; possible-overflow paths round a scaled value and test whether the exponent increased.
- Packed: computes effective address, fetches static or dynamic k-factor, calls `bindec`, scrubs unused packed fields, handles zero mantissas specially, and writes 12 bytes. SNAN packed output sets SNAN/AIOP bits and quiets the source before writing.

### Effective-Address And `fmovm`

`fmovm_calc_ea` decodes the 64 primary effective-address modes through `tbl_fea_mode`. It updates `EXC_EXTWPTR` while fetching extension/displacement words, calls `_imem_read_word/_long` for instruction stream operands, calls `_dmem_read_long` for memory-indirect address fetches, and funnels failures to `iea_iacc` or `iea_dacc`.

`fmovm_dynamic` first fetches the Dn register mask, uses `tbl_fmovm_size` to compute transfer size, calculates effective address, and then:

- For move-out, optionally converts predecrement bit order through `tbl_fmovm_convert`, spills selected FP registers to a temporary stack block, and writes it via `_dmem_write`.
- For move-in, reads a temporary stack block via `_dmem_read` and loads selected FP registers.
- Returns size and string to the caller for the supervisor `fmovm.x Dn,-(a7)` special case so the stack frame can be moved before data is placed on the system stack.

### Numeric Helpers

`_denorm`, `dnrm_lp`, `_round`, `norm`, and `unnorm_fix` are the core bit-manipulation layer. They preserve enough GRS state for IEEE-style rounding and status reporting. `unf_res` and `ovf_res` are used by arithmetic emulators and `fout` to create default results without relying on hardware traps.

`fmul` scales source and destination operands to exponent zero, checks the combined scale factor against per-precision overflow/underflow tables, performs hardware multiply with traps masked, then scales the exponent back or synthesizes overflow/underflow defaults and EXOPs.

## State And Side Effects

- User-visible FPU control registers are saved in the local frame and restored before returning or before `frestore`.
- `USER_FPSR` is a central accumulator. Many emulation routines zero selected fields before recomputing exception status, then OR in hardware FPSR bits after controlled `fmov`/`fmul` operations.
- FP0 is the default result convention for emulation routines; FP1 is used for EXOP when an enabled exception must be passed to the OS handler.
- `EXC_EXTWPTR` tracks the current instruction stream pointer and is advanced by effective-address and immediate fetch helpers. It becomes the updated `EXC_PC` on completed effective-address emulation.
- `%usp` is read/written directly for user-mode exceptions. Supervisor-mode `a7` addressing is handled by moving the real exception frame contents on `%sp`.
- `EXC_A6` is used both as a saved user/supervisor `a6` image and as scratch to recover if helper routines modify the frame pointer slot.
- Memory callouts communicate failure through `%d1`. On failure, handlers build access-error stack frames and branch to `_real_access`.
- Several paths temporarily use the real stack for saved registers, selected FP register blocks, packed k-factor, or result staging; these paths rely on exact stack-depth accounting.

## Dependencies

### OS/Integration Dependencies

- The `_060FPSP_TABLE - 0x80` area must contain valid callout offsets for real exception handlers, memory access helpers, and done/trace/access exits.
- `_imem_read*` and `_dmem_read/write*` must preserve the calling convention expected by this assembly: address in `%a0`, destination/source in `%a1` for block operations, size in `%d0`, data in `%d0` for scalar reads/writes, and failure status in `%d1`.
- Correct MC68060 stack-frame formats, vector offsets, FPU disabled bit in `%pcr`, and FPU instructions are assumed.

### Same-File Dependencies Resolved Later

The following labels are referenced in this chunk but are not defined within lines 1-8269:

- Register access helpers: `load_fpn1`, `load_fpn2`, `store_fpreg`, `fetch_dreg`, `store_dreg_l`, `store_dreg_w`, `store_dreg_b`, `inc_areg`, `dec_areg`.
- Packed/binary conversion helpers: `get_packed`, `decbin`, `bindec`.
- Access-error repair and move-out failure exits: `restore`, `facc_out_b`, `facc_out_w`, `facc_out_l`, `facc_out_d`, `facc_out_x`.
- Arithmetic emulators referenced by `tbl_unsupp` but defined later or outside this chunk: `fin`, `fint`, `fintrz`, `fsqrt`, `fabs`, `fneg`, `fdiv`, `fadd`, `fsgldiv`, `fsglmul`, `fsub`, `fcmp`, `ftst`, `fsin`, `fssqrt`, `fdin`, `fdsqrt`, `fsabs`, `fsneg`, `fdabs`, `fdneg`, `fsdiv`, `fsadd`, `fddiv`, `fdadd`, `fdmul`, `fssub`, `fdsub`.
- Continuation of multiply: `fmul_unfl_ena_sd`, `fmul_may_unfl`, `fmul_not_norm`, and all special-case multiply result labels after this chunk.

## Risks And Fragile Areas

- The callout table ABI is implicit. A wrong `_060FPSP_TABLE` base, offset, or memory-service calling convention would misroute every exception or corrupt the stack through the `rtd` trampoline.
- The local-frame layout is manually shared across all handlers. Any change to `LOCAL_SIZE` or offsets such as `FP_SRC`, `EXC_DREGS`, `USER_FPSR`, or `SPCOND_FLG` would affect nearly every routine.
- Supervisor `-(a7)` and `(a7)+` cases are high risk. Multiple routines move exception frames down or up by 12 bytes while simultaneously preserving pending FP results, EXOPs, and trace frames.
- Access-error conversion is delicate. `iea_iacc`, `iea_dacc`, and `fmovm_*_err` synthesize access-error frames from partially emulated instructions and must preserve enough state to route to `_real_access`.
- `smovcr` is a visible infinite self-branch placeholder. If `_fpsp_inex` ever reaches `finex_fmovcr` in this reduced build, execution would hang unless a later build/link step replaces this symbol.
- `tbl_unsupp` has many self-referential entries for unsupported transcendentals. Incorrect dispatch to those entries would loop at the table address rather than emulate an operation.
- Comments contain historical uncertainty notes, especially around packed INEX/SNAN skewing and `bindec` mutating `FP_SRC` for denorm inputs. These mark known correctness hazards.
- The chunk relies on exact condition-code side effects in bitfield and arithmetic instructions, for example in `dnrm_lp` sticky detection and rounding paths.
- Several routines use branch tables indexed directly from instruction fields. Reserved or malformed opcodes can jump to table self entries; whether that is intentional trap behavior depends on callers outside this chunk.
- The requested range cuts `fmul` before the underflow-enabled single/double continuation and before non-normal multiply cases. A report using only this chunk cannot fully validate multiply semantics.

## Unresolved Cross-Chunk References

- `fmul` is incomplete at line 8269. The visible code has just created an underflow EXOP in FP1 for the extended-precision enabled path; the branch back to the default-result path and the single/double enabled setup are outside this chunk.
- Multiply special cases for NaN, infinity, zero, denormal, may-underflow, and result exception routing are not visible.
- The arithmetic routines named in `tbl_unsupp` are only dispatch targets here; their exact input/output contracts are inferred from comments and call sites, not verified in this chunk.
- Register-file load/store helpers and Dn/An update helpers are required to understand how saved register images synchronize back to user state.
- Packed decimal conversion correctness depends on `get_packed`, `decbin`, and `bindec`, which are outside this range.
- Access-error finalization for move-out writes depends on `facc_out_*` routines outside the chunk.

## Research Notes For Merge

This chunk should be merged as the prologue/control-core section of `pfpsp.S`. It establishes the ABI, frame layout, exception-dispatch policy, and most reusable numeric primitives for later arithmetic chunks. Later chunks need to confirm the unresolved helper contracts, complete `fmul`, and reconcile whether reduced-package placeholder entries such as `smovcr` and self-referential `tbl_unsupp` slots are deliberate for this build.


### chunk_1c732a10d338_0002 lines 8270-14745

# Chunk Research: chunk_1c732a10d338_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/pfpsp.S`  
Line range: 8270-14745

## Scope

This chunk is the final large slice of the 68060 floating-point software package assembly file. It starts in the middle of `fmul` underflow handling and continues through most remaining arithmetic emulation routines, FP/data/address-register helper routines, packed-decimal input/output conversion, and the data-access-error exit path. The file ends at line 14745, so this chunk contains the final source line of `pfpsp.S`.

The visible routines assume the FPSP local frame is based at `%a6`; operands live in frame slots such as `FP_SRC`, `FP_DST`, `FP_SCR0`, and `FP_SCR1`; operand type tags are stored in `STAG` and `DTAG`; and user-visible FP state is accumulated through `USER_FPSR`, `USER_FPCR`, and `USER_FPIAR`.

## APIs And Entry Points

Arithmetic and unary FP emulation entry points defined or completed here:

- `fsin`, `fdin`, `fin`: emulate `fsmove`, `fdmove`, and `fmove` input to the FP register format.
- `fsdiv`, `fddiv`, `fdiv`: divide with extended/single/double precision control.
- `fsneg`, `fdneg`, `fneg`: negate with precision-dependent exception behavior.
- `ftst`: test one operand and set FPSR condition codes.
- `fint`, `fintrz`: integer-rounding operations, including denormal forcing for the hardware instruction path.
- `fsabs`, `fdabs`, `fabs`: absolute value with precision-dependent scaling and exception synthesis.
- `fcmp`: compare two operands and set condition codes, with custom denormal and NaN handling.
- `fsglmul`, `fsgldiv`: single-precision-style multiply/divide operations that reuse some normal multiply/divide special-case handlers.
- `fsadd`, `fdadd`, `fadd`, `fssub`, `fdsub`, `fsub`: add/subtract with operand scaling, zero/infinity/NaN dispatch, and overflow/underflow synthesis.
- `fssqrt`, `fdsqrt`, `fsqrt`: square-root emulation and negative-operand invalid-operation handling.

Shared helper entry points defined here:

- `fetch_dreg`: fetches a Dn/An value selected by `d1` into `d0`.
- `store_dreg_l`, `store_dreg_w`, `store_dreg_b`: stores long/word/byte results into selected data registers.
- `inc_areg`, `dec_areg`: updates address registers for effective-address side effects, including A7 word-alignment rules and side-effect flags.
- `load_fpn1`, `load_fpn2`: load FP register values into `FP_SRC` or `FP_DST`.
- `store_fpreg`: stores `%fp0` into the selected FP register, using stacked copies for fp0/fp1 and `fmovm` transfer for fp2-fp7.
- `get_packed`: fetches a packed decimal operand from memory and converts non-special values to extended binary.
- `decbin`: converts normalized packed BCD to extended precision in `%fp0`.
- `bindec`: converts extended precision input to packed BCD in `FP_SCR0`.
- `PTENRN`, `PTENRP`, `PTENRM`: global power-of-ten tables rounded to nearest, plus, and minus.
- `binstr`: converts a 64-bit binary fraction/integer representation to packed BCD digits.
- `facc_in_b/w/l/d/x`, `facc_out_b/w/l/d/x`: access-failure exits for data memory reads/writes of different sizes.
- `restore`: restores pre-instruction address-register values for postincrement/predecrement effective addresses before access-error exit.

Local jump tables in this range include `tbl_fmul_op`, `tbl_fdiv_op`, `tbl_fsglmul_op`, `tbl_fsgldiv_op`, `tbl_fadd_op`, `tbl_fsub_op`, `tbl_fcmp_op`, register dispatch tables, FP register load/store dispatch tables, and access-restore dispatch tables.

## Control Flow

Most arithmetic routines follow the same pattern:

1. Store or derive rounding precision/mode in `L_SCR3`.
2. Combine `STAG` and `DTAG` into a table index for dyadic operations, or branch on `STAG` for monadic operations.
3. Route normal/denormal numeric operands to a scaled hardware FP operation path.
4. Route zero, infinity, quiet NaN, and signaling NaN cases through small special-case handlers or shared `res_*` routines.
5. Execute a hardware FPU operation on scaled operands, harvest `%fpsr`, clear `%fpcr`, and OR status into `USER_FPSR`.
6. Reinsert the true exponent by subtracting the saved scale factor, or synthesize default overflow/underflow results via `ovf_res`, `unf_res`, or `unf_res4`.
7. If an enabled exception requires an exceptional operand, build the EXOP in `%fp1` by rebiasing the result exponent by `0x6000`.

`fdiv` and `fsgldiv` scale source and destination separately, compute a net scale factor as source minus destination, and then compare against precision-specific overflow/underflow thresholds. Exact boundary cases branch to "may overflow" or "may underflow" probes that execute the operation and inspect the rounded result.

`fadd` and `fsub` call `addsub_scaler2` and then inspect the exponent of the stacked result against precision tables. If the result is exactly the smallest normalized value in single/double precision and `INEX2` is set, they rerun the operation under round-to-zero to decide whether the pre-rounded result was a true underflow. Zero plus/minus zero cases encode Motorola-compatible signed-zero results depending on operand signs and rounding mode.

`fsqrt` uses `scale_sqrt` rather than the add/sub or mul/div scalers. It rejects negative normal inputs and negative infinity with `res_operr`, preserves signed zero, and treats a line exponent case by testing the low exponent bit before deciding underflow or overflow.

`fcmp` usually delegates to hardware `fcmp` after loading the destination into `%fp0`, but it special-cases NaNs to clear the negative condition bit after `res_qnan`/`res_snan`. Denormals are either forced into small normals by setting the integer bit or compared manually when same-signed denormal-vs-normal ordering can be inferred without hardware comparison.

`get_packed` computes the effective address with `_dcalc_ea`, reads 12 bytes through `_dmem_read`, exits through `facc_in_x` on failure, returns directly for packed INF/NAN/zero encodings, and calls `decbin` for normal packed operands.

`decbin` converts packed BCD by building the adjusted decimal exponent, converting mantissa digits into `%fp0`, optionally stripping/appending zeros for large exponents, selecting a rounded power-of-ten table from `RTABLE` and the user's rounding mode/sign bits, scaling by multiply or divide, and reporting a final inexact as `INEX1/AINEX`.

`bindec` is the reverse path. It normalizes denormal/unnormal extended inputs, computes an approximate decimal log (`ILOG`), computes the output digit length from the k-factor, scales the mantissa by a power of ten in a rounding mode chosen by `RBDTBL`, rounds via the local `sintd0` path, adjusts if the rounded integer has too many or too few digits, converts mantissa and exponent through `binstr`, sets OPERR/AIOP if the packed exponent needs a fourth digit, writes packed sign bits, and restores saved integer/FP registers.

The access-error tail is terminal control flow. `facc_*` handlers set the transfer size and FSLW bits, call `restore`, rebuild a 68060 access-error stack frame from the current FPSP frame, restore user FP/control and selected integer registers, unlinks `%a6`, marks supervisor transfer mode when needed, and branches to `_real_access`.

## State And Data Effects

- `USER_FPSR` is the main accrued status sink. The routines OR in hardware `%fpsr` status and manually set masks such as `ovfl_inx_mask`, `unfl_bit`, `dz_mask`, `adz_mask`, `opaop_mask`, and `inx1a_mask`.
- `FPSR_CC` is updated directly for zero, negative, infinity, and NaN special cases. Many routines depend on `neg_bmask`, `z_bmask`, `inf_bmask`, and `nan_bmask`.
- `%fpcr` is repeatedly set to a requested rounding/precision mode or forced modes such as `RZ`, then cleared to zero after the sensitive hardware operation.
- `%fpsr` is commonly cleared before an operation so only new status bits are captured.
- `FP_SCR0` and `FP_SCR1` are scratch extended operands and EXOP staging areas. They are frequently populated by copying `SRC`/`DST`, scaling exponents, storing `%fp0`/`%fp1`, and editing sign/exponent words.
- `L_SCR3` stores current rounding precision/mode; `L_SCR1` and `L_SCR2` are used by packed conversion to preserve FPCR and original sign/exponent data.
- `BINDEC_FLG` aliases `EXC_TEMP` and marks denormal handling in `bindec`.
- Data/address register helpers mutate the emulated register file: D0/D1/A0/A1/A7 use stack-frame slots, D2-D7/A2-A5 remain live CPU registers, A6 is represented by `(%a6)`, and A7 updates use `EXC_A7` or USP depending on context.
- `inc_areg` and `dec_areg` set `SPCOND_FLG` for A7 postincrement/predecrement side effects so later error paths can repair them.
- Packed conversion writes packed decimal output into `FP_SCR0` and uses the global power-of-ten tables as read-only constants.

## Dependencies

Internal helpers referenced but not defined in this chunk include:

- Operand scaling and normalization: `norm`, `scale_to_zero_src`, `scale_to_zero_dst`, `scale_sqrt`, `addsub_scaler2`.
- Exception/default-result helpers: `ovf_res`, `unf_res`, `unf_res4`, `res_qnan`, `res_snan`, `res_operr`, `res_qnan_1op`, `res_snan_1op`.
- Effective-address and memory helpers: `_dcalc_ea`, `_dmem_read`.
- Integer-rounding helper used by packed conversion: `sintd0`.
- OS callouts: `_real_access` is reached directly here; other real exception callouts are reached indirectly through shared exception helpers outside the chunk.

This chunk depends heavily on constants and frame-layout macros defined earlier in the file: `SRC_*`, `DST_*`, `LOCAL_*`, `FP_*`, `EXC_*`, `USER_*`, operand tags (`NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`), FPCR modes (`rn_mode`, `rz_mode`, `rm_mode`, `rp_mode`), precision modes (`s_mode`, `d_mode`), exception bits, accrued masks, and condition-code masks.

Hardware/FPSP dependencies include Motorola m68k/68060 instructions and behavior: `fmovm`, `fadd`, `fsub`, `fmul`, `fdiv`, `fsglmul`, `fsgldiv`, `fsqrt`, `fint`, `fintrz`, `fcmp`, bit-field instructions (`bfextu`, `bfins`), `movc %usp`, and 68881/68882 compatibility rules for infinity integer bits and packed decimal format.

## Risks And Invariants

- The chunk starts inside `fmul` underflow logic. The predecessor labels `fmul_unfl`, `fmul_unfl_dis`, `fmul_unfl_ena_cont`, and `fmul_normal_exit` are outside this chunk and are required to understand the full multiply path.
- Many jump tables rely on tag values and contiguous table ordering. Any mismatch between `STAG`/`DTAG` encodings and table row/column layout silently dispatches to the wrong arithmetic special case.
- Several routines intentionally use hardware FP operations on scaled operands to mirror 68881/68882 rounding and condition-code behavior. Replacing these with integer edits would risk subtle differences in `INEX2`, signed zero, or boundary overflow/underflow handling.
- Enabled exception handling depends on correct EXOP rebiasing with `0x6000`. The sign/exponent word edits in underflow/overflow paths are small but high-risk.
- `fadd`/`fsub` stack manipulation is delicate: result slots and saved `%d2` share the stack during overflow/underflow paths. Wrong cleanup would corrupt return state.
- `store_fpreg` uses a stack round-trip for fp2-fp7 to avoid taking exceptions on denormal or signaling-NaN values. Direct `fmov` changes could alter exception behavior.
- A7 handling is special. Byte-size A7 increments/decrements use two bytes, and access-error repair only adjusts USP for user-mode move-in cases. Changing this path can break exception restart semantics.
- Packed decimal conversion is numerically sensitive. `RTABLE`, `RBDTBL`, `PTENRN`, `PTENRP`, and `PTENRM` must stay aligned with their rounding-mode selection logic; the tables are part of the conversion algorithm, not generic constants.
- `binstr` uses `dbf` with `d0` pre-decremented. LEN must be positive and bounded by callers; otherwise loop count behavior would be wrong.
- Access-error frame construction hardcodes stack offsets and vector/FSLW fields. It assumes the current FPSP frame layout and the OS callout ABI used by `_real_access`.

## Unresolved Cross-Chunk References

- Full `fmul` normal, overflow, and underflow setup is before line 8270.
- Core frame-layout definitions, tag values, FPCR/FPSR masks, and callout stubs are earlier in the file.
- The source of `STAG`/`DTAG` classification, including `set_tag_x` and `unnorm_fix`, is outside this chunk.
- Scaling helpers (`scale_to_zero_*`, `scale_sqrt`, `addsub_scaler2`) and default-result helpers (`ovf_res`, `unf_res`, `unf_res4`) are outside this line range.
- `sintd0` is called by `bindec` but not visible here.
- `_dcalc_ea`, `_dmem_read`, and the broader memory-access failure paths that branch to `facc_in_*`/`facc_out_*` are outside this chunk.
- The exception dispatcher that chooses these arithmetic entry points and stores final results after routine return is outside this range.

