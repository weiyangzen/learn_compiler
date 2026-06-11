# Research: sources/llvm-project/clang/test/DebugInfo/CXX/function-context.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/function-context.cpp`
Purpose: checks that member, namespace, global, and artificial global-init functions use the right debug scope (`C`, `ns`, or file). Key symbols are `C::member_function`, `C::static_member_function`, namespace `ns`, `global_function`, and `global_initialized_variable`. Integration is function-context correctness in DWARF v5 with `DIFile` checksums.
