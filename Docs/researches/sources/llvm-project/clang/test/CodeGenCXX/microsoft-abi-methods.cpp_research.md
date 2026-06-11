# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-methods.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-methods.cpp`
Baseline Microsoft ABI method test for `thiscall`, explicit `__cdecl` methods, vararg methods, static methods, and base constructor/destructor calls. `C`, `Base`, and `Child` are used to ensure definitions and call sites carry the expected calling conventions and manglings; this is a core sanity check for method CC lowering on 32-bit Windows.
