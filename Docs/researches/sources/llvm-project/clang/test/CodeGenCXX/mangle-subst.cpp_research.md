# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-subst.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-subst.cpp`
Purpose: general Itanium substitution coverage for repeated namespaces, types, refs/cv, member pointers, typedef-derived names, nested templates, and construction vtable names. Key symbols include multiple `f` overloads, `f1`/`f2`, `NS::ft3`, `ManglePrefix::f`, and `MangleCtorVTable::Inst`; one run compares current ABI to `-fclang-abi-compat=19`. Integration role: keeps substitution compression correct and stable across compatibility modes. Risk/study: substitution bugs often still produce valid-looking but different symbols.
