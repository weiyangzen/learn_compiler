# Research: sources/llvm-project/clang/test/Sema/pragma-ms_struct.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/pragma-ms_struct.c`
Tests `#pragma ms_struct` toggling and related `ms_struct` attributes under `-fms-extensions`. It covers `on/off/reset`, extra-token warnings, layout-sensitive examples with bitfields and zero-width fields, rejected attribute placement on members/enums, and unsupported `__declspec(ms_struct)`. Integration role is layout-mode switching; risk is ABI drift in packed/bitfield layout.
