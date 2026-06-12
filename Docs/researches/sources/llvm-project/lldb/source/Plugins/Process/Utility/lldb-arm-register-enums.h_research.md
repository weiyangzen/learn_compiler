# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-arm-register-enums.h

## Purpose
This header defines LLDB internal register numbers for 32-bit ARM. These enum values populate the LLDB register-kind slot in `RegisterInfo` tables and provide count/range constants for register contexts.

## Important APIs/data structures
The single anonymous enum in `lldb_private` defines GPRs from `gpr_r0_arm` through `gpr_cpsr_arm`, aliases for `sp`, `lr`, and `pc`, FPU scalar/double/quad registers, exception registers, debug breakpoint registers, and debug watchpoint registers. It also defines `k_num_registers_arm`, `k_num_gpr_registers_arm`, and `k_num_fpr_registers_arm`.

## Control flow
There is no runtime control flow. Values are assigned by enum ordering, with range markers such as `k_first_gpr_arm`, `k_last_gpr_arm`, `k_first_fpr_arm`, and `k_last_fpr_arm`.

## Dependencies
This header has no external includes beyond its guard. It is consumed by ARM register info and register context files that require stable LLDB numbering.

## Integration points
ARM `RegisterInfo` tables use these values in the LLDB register-number field. Register contexts use the range and count constants to build register sets and identify GPR/FPR/debug groups.

## Risks
Changing enum order changes persisted assumptions in register tables, invalidation lists, tests, and potentially remote register numbering. The FPU enum includes overlapping architectural views (`s`, `d`, and `q`) as separate LLDB registers, requiring register contexts to maintain alias coherency.

## Test/build signals
Build failures catch missing enum names in consumers. Runtime tests should validate ARM register listing, alias reads across `s`/`d`/`q`, debug register availability, and generic SP/LR/PC mappings in the related register info tables.
