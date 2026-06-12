# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-ppc64-register-enums.h

## Purpose
This header defines LLDB internal register numbers and group counts for big-endian PPC64 register contexts and metadata tables.

## Important APIs/data structures
The enum defines GPRs `r0`-`r31`, `cr`, `msr`, `xer`, `lr`, `ctr`, `pc`, FPRs `f0`-`f31` plus `fpscr`, VMX registers `vr0`-`vr31` plus `vscr` and `vrsave`, VSX registers `vs0`-`vs63`, and count constants for each group and all registers.

## Control flow
There is no runtime logic. Group markers such as `k_first_gpr_ppc64`, `k_last_gpr_ppc64`, `k_first_vsx_ppc64`, and `k_last_vsx_ppc64` derive counts by enum arithmetic.

## Dependencies
The header has only its include guard. Consumers rely on the global enum constants when constructing PPC64 `RegisterInfo` arrays and register sets.

## Integration points
`RegisterInfos_ppc64.h` uses these constants in each `RegisterInfo` entry. Register contexts use count constants to form GPR, FPR, VMX, and VSX sets and to validate table sizes.

## Risks
Global-scope enum constants can collide in broad include contexts. Enum order must remain synchronized with `RegisterInfos_ppc64.h` and PPC64 DWARF mapping. VMX/VSX architectural overlap needs careful handling by register context implementations.

## Test/build signals
The PPC64 register info table has a `static_assert` against `k_num_registers_ppc64`. Runtime validation should cover group counts, vector register display, VSX ordering, and generic PC/LR/CR mappings.
