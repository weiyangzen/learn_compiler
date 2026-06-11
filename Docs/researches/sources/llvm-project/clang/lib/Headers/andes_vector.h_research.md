# Research: sources/llvm-project/clang/lib/Headers/andes_vector.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/andes_vector.h`
- Purpose: thin enablement header for Andes RISC-V vector intrinsics.
- Symbols/configuration: includes `"riscv_vector.h"`, applies `#pragma clang riscv intrinsic andes_vector`, and defines feature macros such as `__riscv_intrinsic_xandesvbfhcvt` and `__riscv_intrinsic_xandesvdot`.
- Dependencies/integration: purely declarative; its role is to switch Clang into the Andes intrinsic namespace and advertise available extension families.
- Risks/study notes: no wrappers exist here, so behavior is driven by the included RISC-V vector header and compiler pragma support.
