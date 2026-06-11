# Research: sources/llvm-project/clang/test/CodeGenCXX/implicit-record-visibility.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/implicit-record-visibility.cpp`
- Purpose: verifies builtin/standard helper record types used in function signatures keep appropriate visibility under `-fvisibility=hidden`.
- Important symbols/config: includes `<stdarg.h>` and `<typeinfo>`; function `f(va_list)` uses `typeid(f)`.
- Dependencies/integration: hidden-visibility build on Linux; `CHECK` requires typeinfo/type name for `void (__va_list_tag*)` to remain linkonce_odr, not hidden-internalized.
- Risks/study notes: symbol visibility correctness test for ABI-support types.
