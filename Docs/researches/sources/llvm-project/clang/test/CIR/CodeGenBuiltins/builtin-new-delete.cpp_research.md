# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-new-delete.cpp

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-new-delete.cpp`
- Purpose: checks builtin forms of C++ allocation/deallocation operators, including sized delete, and verifies builtin-related attributes survive lowering.
- Important symbols: `__builtin_operator_new`, `__builtin_operator_delete`, mangled callees `_Znwm`, `_ZdlPv`, `_ZdlPvm`; CIR attaches `allocsize` and `builtin`, LLVM/OGCG check attribute groups containing `builtin`.
- Dependencies/integration/risk/study notes: integration is ABI-sensitive because these are ordinary operator calls with special builtin provenance; risk is dropping builtin attributes or selecting the wrong delete overload.
