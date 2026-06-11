# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing_more.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_enum_printing_more.cpp`
Follow-up AST-print test distinguishing unscoped vs scoped enumerator printing in NTTP specializations. `tmpl_1`..`tmpl_4` verify that unscoped enumerators print globally visible names while scoped ones keep enum qualification. Integration role is user-facing template specialization printing.
