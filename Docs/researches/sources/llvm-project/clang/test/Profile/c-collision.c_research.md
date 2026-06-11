# Research: sources/llvm-project/clang/test/Profile/c-collision.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/c-collision.c`
Purpose: verifies that a small CFG/source change alters the function hash used for profile matching. Important symbol is `foo`; the `EXTRA` macro inserts one nested `if`, and the test checks the second hash field in `@__profd_foo` changes while the name hash remains stable. Integration role: guards stale-profile detection accuracy. Study note: the test documents hash sensitivity to structural differences, not whitespace/source-order trivia.
