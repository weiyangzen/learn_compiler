# Research: sources/linux/arch/mips/include/asm/msa.h

## Purpose
This header defines the Linux-facing interface to MIPS SIMD Architecture (MSA) state management. It provides save/restore hooks, vector register read/write dispatch, enable/disable helpers, and accessor generation for MSA control registers.

## Important APIs/data structures
- External save/restore/init hooks: `_save_msa()`, `_restore_msa()`, `_init_msa_upper()`.
- Vector register accessors: `read_msa_wr_b/h/w/d`, `write_msa_wr_b/h/w/d`, plus format-dispatch helpers `read_msa_wr()` and `write_msa_wr()`.
- State helpers: `enable_msa()`, `disable_msa()`, `is_msa_enabled()`, `thread_msa_context_live()`, `save_msa()`, `restore_msa()`, `init_msa_upper()`.
- Toolchain compatibility macros for `cfcmsa`/`ctcmsa`.
- Generated control-register accessors from `__BUILD_MSA_CTL_REG`, covering `ir`, `csr`, `access`, `save`, `modify`, `request`, `map`, `unmap`.
- Register/bit definitions for `MSA_IR_*` and `MSA_CSR_*`.

## Control flow
1. Callers check `cpu_has_msa` and may enable/disable MSA by toggling `Config5.MSAEN` with hazard handling.
2. Per-task context code calls `save_msa()` / `restore_msa()` as needed.
3. `read_msa_wr()` and `write_msa_wr()` switch on the element format and dispatch to the width-specific low-level helper.
4. Control-register accessors emit either raw encoded instructions or toolchain-native mnemonics depending on assembler support.

## Dependencies
- Includes `mipsregs.h` and, in C mode, `inst.h`.
- Depends on `union fpureg`, `enum msa_2b_fmt`, thread flags, `cpu_has_msa`, and CP0 config helpers/hazards.

## Integration points
- FPU/MSA context switching, signal handling, ptrace/debug code, and any kernel component inspecting MSA vector state.
- Toolchain fallback logic keeps the header usable with assemblers lacking explicit MSA mnemonic support.

## Risks
- Incorrect enable/disable sequencing would fault on MSA instructions or corrupt lazy context management.
- Format-dispatch helpers call `BUG()` on invalid formats, so bad callers cause fatal kernel failures.
- Toolchain compatibility macros are subtle and must exactly encode the intended instructions.

## Test/build signals
- Build signal is successful compilation with and without `TOOLCHAIN_SUPPORTS_MSA`.
- Runtime signals include correct MSA context preservation, successful vector register inspection, and proper MSA control-register access.
