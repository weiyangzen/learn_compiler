# Research: sources/llvm-project/clang/test/SemaCXX/microsoft-new-delete.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/microsoft-new-delete.cpp`
- `Purpose / integration`: Tests MS compatibility for placement `new[]` overload resolution and argument binding.
- `Key points`: `new(arbitrary) int[4]` is accepted; other cases reject private copy ctor use, non-const ref binding to bit-fields, private-base conversions, and brace-init behavior for placement args. The integration role is MSVC-like overload selection for array-new placement forms.
