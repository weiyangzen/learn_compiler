# Research: sources/llvm-project/clang/test/SemaCXX/calling-conv-compat.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/calling-conv-compat.cpp`
Purpose: large Windows/MS-ABI compatibility matrix for free-function, reference, member-function, member-pointer, lambda, and template interactions with calling conventions. Important symbols: many `free_func_*`, `cb_*` callbacks, `NonVariadic`, `Variadic`, `MultiChunkDecls`, `MemberPointers`, `Lambdas`, `D50526`. Dependencies/config: Win32 i686 and x86_64 with `-fms-extensions`, with many 32-bit-only expectations. Integration role: locks conversion and overload rules for `__cdecl`, `__stdcall`, `__fastcall`, `__thiscall`, including inheritance and declarator-chunk edge cases. Risks/study notes: very target-specific; expected results differ materially between 32-bit and 64-bit.
