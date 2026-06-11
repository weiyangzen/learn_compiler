# Research: sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OpenMPKinds.def`
- X-macro data list for OpenMP clause sub-kinds, modifiers, and related taxonomies.
- Important content:
  - Enumerates schedule kinds/modifiers, depend kinds, map kinds/modifiers, default/defaultmap categories, device types/modifiers, order/reduction/bind kinds, and newer 6.0/6.1 items.
  - Includes OpenACC-interoperability extension `ompx_hold`.
- Dependencies/configuration:
  - Each category is emitted only if the includer defines the corresponding macro.
- Integration role:
  - Shared table for generating enums and name maps in OpenMP support code without duplicating lists.
- Risks:
  - Category ordering feeds generated enum values in `OpenMPKinds.h`.
- Study notes:
  - This file carries specification-version growth directly; note the explicitly labeled OpenMP 6.0 and 6.1 additions.
