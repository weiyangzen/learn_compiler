# Research: sources/llvm-project/clang/test/SemaCXX/decl-microsoft-call-conv.cpp

Source group: `group-006070-e3f876172867`
Grouped report: `Docs/researches/groups/group-006070-e3f876172867_research.md`

## `sources/llvm-project/clang/test/SemaCXX/decl-microsoft-call-conv.cpp`
- Purpose: exhaustive Windows/MS ABI semantic test for calling conventions on free functions, members, templates, friends, variadics, and special cases.
- Important symbols: `__cdecl`, `__stdcall`, `__fastcall`, `__thiscall`, `__vectorcall`; redeclaration mismatches; member/static member rules; template specializations; friend declarations; lambda call operator deduction.
- Dependencies/configuration: i686 Win32 and MinGW triples, with/without `-fms-extensions`; some expectations gated by `MSABI`.
- Integration role: central ABI-facing Sema coverage ensuring calling convention is part of the function type/redeclaration contract where appropriate.
- Risks/study notes: especially relevant for ABI/binary-tooling work; template specialization redeclarations and member typedef-adjusted conventions are subtle.
