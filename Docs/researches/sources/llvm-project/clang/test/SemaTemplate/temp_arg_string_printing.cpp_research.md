# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_string_printing.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_string_printing.cpp`
AST-print regression for string/class NTTP pretty-printing using structural string wrapper `Str` and builtin `__make_integer_seq`. `ASCII<"...">` instantiations cover narrow, wide, UTF-8/16/32, escapes, raw strings, embedded nulls, and non-string arrays, verified with `FileCheck`. Integration role is tooling-facing printing stability for class NTTPs representing strings.
