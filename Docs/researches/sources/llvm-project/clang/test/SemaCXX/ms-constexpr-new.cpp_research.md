# Research: sources/llvm-project/clang/test/SemaCXX/ms-constexpr-new.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-constexpr-new.cpp`
- `Purpose / integration`: Version-gated test for `[[msvc::constexpr]]` support around placement `new` in constant expressions.
- `Key points`: With compatibility version `19.33`, placement `new` inside `construct_at`-style functions is supported; with `19.32`, the attribute is unknown and constant evaluation fails with pre-C++2c placement-new notes. Integration role is dialect/version conditioning of a vendor extension.
