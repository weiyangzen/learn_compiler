# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_mips64.h

## Purpose
This textually included header defines the MIPS64 `RegisterInfo` table used by LLDB process register contexts. It is active only when `DECLARE_REGISTER_INFOS_MIPS64_STRUCT` is defined by the including translation unit, which lets platform code supply the concrete register storage structs before materializing `g_register_infos_mips64`.

## Important APIs/data structures
The central data structure is `static RegisterInfo g_register_infos_mips64[]`. The file uses `GPR_OFFSET`, `FPR_OFFSET`, `DEFINE_GPR`, `DEFINE_FPR`, and `DEFINE_FPR_INFO` macros to generate entries for general-purpose registers, floating-point registers, and FPU control/info registers. Each entry carries register name, alternate name, byte size, byte offset, encoding, display format, EHFrame/DWARF/generic/process/LLDB register numbers, and null container/invalidation metadata.

## Control flow
There is no runtime control flow. Inclusion-time macro expansion builds a fixed register table for GPRs `zero` through `dummy`, FPRs `f0` through `f31`, `fcsr`, and `fir`. A `static_assert` checks the entry count against `k_num_registers_mips64`.

## Dependencies
The header depends on including code to define `GPR_freebsd_mips`, `FPR_freebsd_mips`, MIPS64 register-number enums such as `gpr_*_mips64` and `fpr_*_mips64`, and the LLDB `RegisterInfo` type and register constants. It includes `<cstddef>`, `lldb/Core/dwarf.h`, and `llvm/Support/Compiler.h`.

## Integration points
Register context implementations include this file after defining the declaration macro and appropriate register storage layouts. Generic mappings mark `r4`-`r11` as argument registers, `sp`, `r30` as frame pointer, `ra`, `sr`, and `pc` for LLDB's architecture-neutral register queries.

## Risks
Offset macros assume the FreeBSD MIPS GPR/FPR layout and contiguous extended storage. Incorrect struct definitions or enum ordering will silently corrupt register reads until caught by tests or static count checks. The comment says platform classes may update size and offset, so consumers must not treat this table as universally final.

## Test/build signals
The strongest build signal is the `static_assert` comparing the table size with `k_num_registers_mips64`. Functional validation should cover register read/write, unwinding, argument extraction, and floating-point display on MIPS64 targets.
