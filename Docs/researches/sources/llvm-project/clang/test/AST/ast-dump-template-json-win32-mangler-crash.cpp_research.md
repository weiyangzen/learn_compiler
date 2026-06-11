# Research: sources/llvm-project/clang/test/AST/ast-dump-template-json-win32-mangler-crash.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-template-json-win32-mangler-crash.cpp`
Purpose: a narrow crash regression for JSON dumping on Win32 mangling paths. Important symbols are partial specialization `A<int T::*>` and its `static constexpr` members; the only assertion is that JSON output must not contain `"mangledName"`. Integration role: protects the dumper from asking the Win32 mangler for unsupported names in this template pattern; risk is low breadth but high value as a targeted crash sentinel.
