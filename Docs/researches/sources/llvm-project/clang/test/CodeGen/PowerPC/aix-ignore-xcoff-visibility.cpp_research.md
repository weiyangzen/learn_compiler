# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-ignore-xcoff-visibility.cpp

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-ignore-xcoff-visibility.cpp`
Purpose: checks how `-mignore-xcoff-visibility` suppresses IR visibility derived from attributes/pragmas/templates on AIX; important symbols are hidden/protected globals and functions (`foo_h`, `b`, `zoo_extern_h`, `bar`), inline class/template members, and pragma-hidden `pramb/prambar`; integration role is defining whether XCOFF visibility annotations affect emitted LLVM IR; risk/study note: the file is valuable because it covers globals, declarations, inline methods, weak_odr/linkonce_odr members, and pragma scope in one place.
