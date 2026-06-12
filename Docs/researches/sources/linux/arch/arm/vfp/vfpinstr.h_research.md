# Research: sources/linux/arch/arm/vfp/vfpinstr.h

## Purpose
This header defines VFP instruction decode macros and direct FPSCR/FPEXC register access helpers used by the ARM VFP exception handler and software emulator.

## Important APIs/data structures
- Instruction classification macros:
  - `INST_CPRTDO()`, `INST_CPRT()`, `INST_CPRT_L()`, `INST_CPRT_Rd()`, `INST_CPRT_OP()`
  - `INST_CPNUM()`, `CPNUM()`
- Opcode-family masks and indexers:
  - `FOP_*`, `FOP_TO_IDX()`
  - `FEXT_*`, `FEXT_TO_IDX()`
- Register extractors:
  - `vfp_get_sd()`, `vfp_get_dd()`, `vfp_get_sm()`, `vfp_get_dm()`, `vfp_get_sn()`, `vfp_get_dn()`
- Precision test:
  - `vfp_single()`
- Condition flag bits:
  - `FPSCR_N`, `FPSCR_Z`, `FPSCR_C`, `FPSCR_V`
- Inline coprocessor register helpers:
  - `fmrx(_vfp_)`
  - `fmxr(_vfp_, _var_)`
- Emulator entry point declarations:
  - `vfp_single_cpdo()`
  - `vfp_single_cprt()`
  - `vfp_double_cpdo()`

## Control flow
No direct runtime flow beyond inline register access. The macros break raw ARM VFP instructions into operation families, precision, source/destination register numbers, and comparison/control flags so the C emulators can dispatch efficiently.

## Dependencies
- Requires `struct pt_regs` visibility for the `vfp_single_cprt()` prototype.
- Relies on assembler support for `vmrs` and `vmsr`.

## Integration points
- Used heavily by `vfpmodule.c`, `vfpsingle.c`, and `vfpdouble.c`.
- Serves as the decode contract between raw trapped opcodes and emulator dispatch tables.

## Risks
- Bitfield extraction must exactly match ARM VFP encoding; any drift produces silent misdecode.
- Inline `fmrx`/`fmxr` helpers execute privileged VFP register accesses, so misuse outside protected contexts is dangerous.

## Test/build signals
- Compile-time signal is successful inclusion across all VFP source files.
- Runtime signal is correct opcode dispatch and FPSCR/FPEXC access during VFP bounce handling.
