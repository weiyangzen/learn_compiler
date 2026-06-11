# Research: sources/llvm-project/clang/test/CIR/CodeGen/mem-expr-fn.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/mem-expr-fn.cpp`
- Purpose: verifies member-expression access to a static member function produces a function pointer, not an object-bound callable.
- Important symbols/configuration: `WithStaticMem::StaticMem`, `use(WithStaticMem m)`; CIR uses `cir.get_global` for `_ZN13WithStaticMem9StaticMemEv` and stores it in local `x`.
- Dependencies/integration: covers member-expression semantic resolution and function-pointer materialization.
- Risks/study notes: useful as a narrow regression test for distinguishing static member lookup from non-static member access in CIR codegen.
