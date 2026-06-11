# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-user-defined-literal.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-user-defined-literal.cpp`
User-defined literal codegen coverage for cooked, raw, and template-char-pack literal operators, including use inside `decltype` and template contexts. Important operators are `_x`, `_y`, `_z`, `_f`, `_r`, `_t`, with callers `f`, `g`, `i`, and `h`; the main risk is mangling or call-signature mismatches, especially for template literal operators.
