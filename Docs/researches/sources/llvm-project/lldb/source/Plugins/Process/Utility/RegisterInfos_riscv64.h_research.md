# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_riscv64.h

## Purpose
This header provides RISC-V 64-bit register metadata for LLDB process utilities. It is a textual include guarded by `DECLARE_REGISTER_INFOS_RISCV64_STRUCT` and expects the including context to define register-bank offset macros.

## Important APIs/data structures
The file defines three arrays rather than one combined table: `g_register_infos_riscv64_gpr[]`, `g_register_infos_riscv64_fpr[]`, and `g_register_infos_riscv64_vpr[]`. Macro helpers generate 64-bit GPR/FPR entries, `fcsr`, and placeholder vector register entries. Register-kind metadata uses RISC-V DWARF numbers, generic LLDB numbers, and LLDB enum values.

## Control flow
There is no runtime flow. Preprocessor checks enforce `GPR_OFFSET` and `FPR_OFFSET`, then macro expansion emits GPRs, FPRs, and VPRs. GPRs include `pc`, ABI names and `xN` aliases, with `tp` mapped to `LLDB_REGNUM_GENERIC_TP`.

## Dependencies
The file depends on `Utility/RISCV_DWARF_Registers.h`, `lldb-riscv-register-enums.h`, LLDB register constants and types, and includer-provided offset macros. It assumes enum values such as `gpr_first_riscv`, `fpr_first_riscv`, and `vpr_*_riscv`.

## Integration points
Register context implementations can expose only the register banks supported by the target, combining these arrays or selecting them by hardware feature. Generic mappings support stack unwinding, calls, argument display, and thread-pointer lookup.

## Risks
The separate arrays require consumers to maintain a consistent combined order when building register sets. Vector registers default to 16-byte size and zero offset, explicitly requiring runtime correction. Like RV32, this file lacks a local `static_assert` on counts.

## Test/build signals
Compile-time guards catch missing offset macros. Runtime validation should cover RV64 GPR/FPR register read/write, `tp` generic lookup, vector register metadata after feature discovery, and consistency with `k_num_registers_riscv`.
