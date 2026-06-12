# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_riscv32.h

## Purpose
This textual header defines the 32-bit little-endian RISC-V register table for LLDB. It is included only when `DECLARE_REGISTER_INFOS_RISCV32_STRUCT` is defined and requires the includer to provide `GPR_OFFSET` and `FPR_OFFSET` macros.

## Important APIs/data structures
The exported table is `static lldb_private::RegisterInfo g_register_infos_riscv32_le[]`. Macro helpers generate 32-bit GPR entries, 32-bit FPR entries, the `fcsr` control register, and scalable vector placeholder entries. Register-kind arrays map EHFrame and DWARF to `riscv_dwarf::dwarf_*`, generic LLDB roles, and LLDB enum values from `lldb-riscv-register-enums.h`.

## Control flow
The file performs compile-time checks for required offset macros, then expands a fixed register list. GPR entries start with `pc`, then ABI names with alternate `xN` names, and end with `zero`. FPR entries use ABI names with alternate `fN` names. Vector registers `v0`-`v31` use size 16 and offset 0 placeholders.

## Dependencies
Dependencies include `Utility/RISCV_DWARF_Registers.h`, `lldb-riscv-register-enums.h`, core LLDB defines/enumerations/private declarations, and the includer's offset functions.

## Integration points
RISC-V register contexts use this table for register numbering, generic `pc`, `ra`, `sp`, `fp`, and argument mappings. Vector offsets are expected to be corrected at runtime by code aware of the current vector length and register storage.

## Risks
The table has no `static_assert` count check in this file. Placeholder vector sizes and offsets can mislead consumers if runtime adjustment is skipped. The `zero` register is listed after `x31` while enum order places `x0` last after `x31`, so offset formulas intentionally depend on enum ordering.

## Test/build signals
Build failures occur if `GPR_OFFSET` or `FPR_OFFSET` is absent. Runtime tests should inspect all ABI and numeric aliases, `fcsr`, vector register sizing after runtime adjustment, and argument/backtrace behavior on RV32.
