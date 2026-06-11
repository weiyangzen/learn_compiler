# Research: sources/llvm-project/clang/test/SemaCXX/destructor.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/destructor.cpp`
Purpose: very broad destructor semantics suite spanning syntax restrictions, lookup, invalid declarations, template instantiation, non-virtual-dtor warnings, explicit destructor calls, typedef/alias handling, ambiguity recovery, and several PR regressions. Important config includes Itanium vs MS ABI and a self-included system-header mode for delete-non-virtual-dtor warnings; key namespaces include `test6`, `nonvirtualdtor`, `dnvd`, `PR44978`, and `GH121706`. Integration role: central destructor/parser/Sema warning test with ABI-sensitive behavior; risk is extremely broad because destructor rules cut across parsing, lookup, special members, warnings, and template instantiation.
