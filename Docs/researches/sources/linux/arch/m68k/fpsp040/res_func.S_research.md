# Research: sources/linux/arch/m68k/fpsp040/res_func.S
## Purpose
`res_func` is the unsupported-format/data completion engine. It normalizes or denormalizes operands so the hardware 68040 can retry supported operations, and it also fully handles packed move-out conversions, including user-memory writes and reportable conversion exceptions.

## Important APIs/Data Structures
The public entry points are `.global res_func` and `.global p_move`. Data tables `sp_bnds` and `dp_bnds` encode single- and double-precision exponent boundaries used during conversion decisions. The file intensively uses `DNRM_FLG`, `RES_FLG`, `CU_ONLY`, `DY_MO_FLG`, `STAG`, `DTAG`, `ETEMP`, `FPTEMP`, `CMDREG1B`, `USER_FPSR`, and multiple scratch slots from `fpsp.h`. Important internal regions include `cu_*` handlers for computationally unique instructions, `wrap_*` sections for arithmetic writeback, and `opclass3` plus `p_move*` code for move-out/packed formatting.

## Control Flow
`res_func` clears denorm/result flags, distinguishes dyadic from monadic work, and normalizes denormal destination operands first when required. It then branches by instruction class: move-out opclass 3, monadic versus dyadic arithmetic, or special CU-only operations such as `fmove`, `fabs`, `fneg`, and `ftst`. For supported computations it may round to forced or user precision, detect overflow/underflow boundaries, call `t_ovfl` or `denorm`, and write the repaired operand back to the frame. Later sections handle wrapped add/sub/cmp/mul behavior, NaN/infinity screening, integer destination conversion, forced underflow/overflow packaging, and packed-decimal move-out via `bindec` and `mem_write`.

## Dependencies
This file imports `mem_write`, `bindec`, `get_fline`, `round`, `denorm`, `dest_ext`, `dest_dbl`, `dest_sgl`, `unf_sub`, `nrm_set`, `dnrm_lp`, `ovf_res`, `reg_dest`, `t_ovfl`, and `t_unfl`. It depends on `fpsp.h` for every stateful field and on prior preprocessing from `get_op.S` to set tags and dyadic/monadic flags.

## Integration Points
Unsupported-format trap handling reaches this file after `get_op.S` has normalized only what cannot be deferred. The repaired stack-frame operands are either restored into the 040 for hardware retry or, in packed move-out cases, written directly to user memory and completed in software. Exception status set here flows into `gen_except.S`, and helper calls like `round`, `nrm_set`, and `t_ovfl` make this file a major integrator of the FPSP library.

## Risks
This is one of the highest-complexity files in the subset. It mixes control-flow for retry-in-hardware, software completion, destination-format conversion, packed decimal emission, and exception packaging. State flags such as `CU_ONLY`, `DNRM_FLG`, and `RES_FLG` are reused across many paths, so a missed initialization or fallthrough bug could send the wrong completion strategy downstream.

## Test/Build Signals
The file exports multiple entry points and references a wide set of helper objects, making link success a useful signal. Comments clearly state that it is only for unsupported-format/data vector 55 handling and outline special behavior for packed move-out. The dense label structure around wrap/add/sub/mul paths suggests the original authors expected careful path-by-path verification rather than broad unit tests.
