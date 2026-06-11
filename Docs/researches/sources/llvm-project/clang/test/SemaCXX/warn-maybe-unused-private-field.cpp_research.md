# Research: sources/llvm-project/clang/test/SemaCXX/warn-maybe-unused-private-field.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-maybe-unused-private-field.cpp`
Purpose: confirms `-Wunused-private-field` respects `[[maybe_unused]]`. The file is intentionally tiny: `field1` suppresses, `field2` warns; this is a straightforward attribute-handling regression test.
