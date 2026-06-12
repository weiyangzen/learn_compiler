# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-ppc64le-register-enums.h

## Purpose
This header defines LLDB internal register numbers for PPC64LE. The ordering reflects the little-endian/Linux register layout used by the companion register info table.

## Important APIs/data structures
The enum covers GPRs `r0`-`r31`, Linux-specific/control GPR fields `pc`, `msr`, `origr3`, `ctr`, `lr`, `xer`, `cr`, `softe`, and `trap`, FPRs and `fpscr`, VMX registers and status/save registers, VSX registers `vs0`-`vs63`, plus group count constants.

## Control flow
The header has no runtime flow. Sequential enum values and first/last markers define register numbering and derived counts.

## Dependencies
It has only an include guard. It is consumed by PPC64LE register metadata and register context code.

## Integration points
`RegisterInfos_ppc64le.h` uses these enum constants to populate the LLDB register-kind slot. Register contexts use the group markers to report register sets and validate array sizes.

## Risks
The GPR order differs from big-endian PPC64, so sharing code that assumes `cr/msr/xer/lr/ctr/pc` order would be wrong. Enum changes must be synchronized with the generated table and DWARF mappings. The companion table should be checked for VSX list consistency because enum order expects `vs60`.

## Test/build signals
The companion table asserts `k_num_registers_ppc64le`. Runtime tests should verify Linux PPC64LE GPR ordering, `origr3` exposure, vector groups, and PC/LR/CR generic behavior.
