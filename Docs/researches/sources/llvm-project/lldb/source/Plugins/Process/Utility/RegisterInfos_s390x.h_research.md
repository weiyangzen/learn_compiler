# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/RegisterInfos_s390x.h

## Purpose
This header defines the s390x `RegisterInfo` table for LLDB under `DECLARE_REGISTER_INFOS_S390X_STRUCT`. It maps Linux s390x user register areas into LLDB register names, generic roles, DWARF numbers, and LLDB register numbers.

## Important APIs/data structures
The main output is `static RegisterInfo g_register_infos_s390x[]`. Offset macros define GPR offsets after the PSW fields, ACR offsets after the GPR bank, and FPR offsets in the floating-point area. Macros distinguish DWARF-backed registers from Linux-only or control registers with no DWARF number.

## Control flow
All work is compile-time table construction. The table emits GPRs `r0`-`r15`, access registers `acr0`-`acr15`, PSW mask/address registers `pswm` and `pswa`, FPRs `f0`-`f15`, `fpc`, and Linux-specific `orig_r2`, `last_break`, and `system_call`.

## Dependencies
The file depends on LLDB register constants and formats, s390x DWARF constants named `dwarf_*_s390x`, LLDB enum constants from `lldb-s390x-register-enums.h`, and `RegisterInfo`. It includes `<cstddef>` and `llvm/Support/Compiler.h`.

## Integration points
s390x register contexts use this table to expose PC through `pswa`, flags through `pswm`, stack pointer through `r15`, frame pointer through `r11`, and arguments through `r2`-`r6`. Linux-only registers are available for syscall/debug state.

## Risks
Several offsets are hard-coded, not `offsetof`-based, so any kernel layout change or alternate platform layout needs explicit review. `last_break` and `system_call` have offset 0 placeholders, which may require platform-specific correction.

## Test/build signals
The table count is checked against `k_num_registers_s390x`. Tests should verify PSW-derived PC/flags, Linux-only register availability, syscall-stop behavior, and unwinding/argument extraction on s390x.
