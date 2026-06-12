# Research: sources/llvm-project/lldb/source/Utility/RISCV_DWARF_Registers.h

## Purpose
Defines LLDB's RISC-V DWARF register-number constants in the `riscv_dwarf` namespace. It is a pure declaration header used to keep register-number mapping stable across unwind, register context, and debug-info consumers.

## Important APIs/Data Structures
The single anonymous enum maps general-purpose registers `x0` through `x31`, floating-point registers `f0` through `f31`, vector registers `v0` through `v31`, selected CSRs, ABI aliases, and a mock program-counter register. Important ranges include GPRs 0-31, FPRs 32-63, vector registers 96-127, and CSR numbers beginning at 4096.

## Control Flow
There is no runtime control flow. Consumers include this header and refer to symbolic constants instead of raw DWARF register numbers.

## Dependencies
Includes `lldb/lldb-private.h` only. No implementation dependencies or generated tables are present in this file.

## Integration Points
Register context implementations, unwind plans, architecture plugins, and DWARF consumers can align on these symbolic names. ABI aliases such as `dwarf_gpr_sp`, `dwarf_gpr_ra`, and `dwarf_fpr_fa0` bridge architectural names and calling-convention names.

## Risks
Because this file is a numeric contract, mistakes are high impact: changed values can break unwinding, register reads, expression evaluation, or remote register mapping. The mock PC value is outside the normal register ranges and should be treated as LLDB-specific.

## Test/Build Signals
Build failures would show missing symbols in RISC-V code. Tests should validate DWARF register translation tables, ABI alias equality, vector CSR handling, and that register numbers match the RISC-V psABI/DWARF expectations.
