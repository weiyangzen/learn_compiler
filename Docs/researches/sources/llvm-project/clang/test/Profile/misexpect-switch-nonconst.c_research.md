# Research: sources/llvm-project/clang/test/Profile/misexpect-switch-nonconst.c

Source group: `group-006030-054dac8a6db5`
Grouped report: `Docs/researches/groups/group-006030-054dac8a6db5_research.md`

## `sources/llvm-project/clang/test/Profile/misexpect-switch-nonconst.c`
Purpose: verifies no misexpect warning when a switch expectation uses a non-constant expected value (`rand()`). Important symbol is `main` with nested loops and `switch (__builtin_expect(condition, rand()))`. Integration role: diagnostic suppressor test matching the branch non-const case. Study note: source is intentionally heavier only to give realistic profile shape.
