# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_arm.h

## Purpose
This header emits ARM `RegisterInfo` definitions when included with `DECLARE_REGISTER_INFOS_ARM_STRUCT`. It is a macro-driven table source for ARM GPR, VFP/NEON, TLS, exception, and hardware debug registers.

## Important APIs/data structures
The header requires including code to define `GPR_OFFSET`, `FPU_OFFSET`, `FPSCR_OFFSET`, `TLS_OFFSET`, `EXC_OFFSET`, and `DEFINE_DBG`. It declares LLDB register-number enums for GPRs, FPU s/d/q registers, TLS, exception registers, and debug registers. It defines invalidation/containment arrays for overlapping NEON s, d, and q registers, then emits `g_register_infos_arm`.

## Control flow
The header has include-time control flow through `#ifdef DECLARE_REGISTER_INFOS_ARM_STRUCT` and `#error` checks for required macros. Runtime behavior is declarative: LLDB uses the emitted table to resolve names, sizes, offsets, encodings, generic roles, DWARF/EHFrame mappings, and invalidation relationships.

## Dependencies
It depends on LLDB defines/enumerations/private types, `Utility/ARM_DWARF_Registers.h`, and `Utility/ARM_ehframe_Registers.h`. It relies on offset macros supplied by `RegisterInfoPOSIX_arm.cpp`.

## Integration points
`RegisterInfoPOSIX_arm.cpp` includes this header to materialize the ARM table. The generated `g_register_infos_arm` entries feed register enumeration, expression register lookup, unwinding, and overlapping vector register cache invalidation.

## Risks
The macro contract is strict; missing or incorrect offset macros break compilation or generate wrong offsets. Overlap metadata among s/d/q registers is dense and easy to corrupt. Exception and debug registers are in the table even though not all register-set consumers expose them.

## Test/build signals
The compile-time macro checks and static assertions in the including file catch some errors. Behavioral tests should verify NEON alias invalidation, generic roles for sp/lr/pc/cpsr, and table-size consistency with `k_num_registers`.
