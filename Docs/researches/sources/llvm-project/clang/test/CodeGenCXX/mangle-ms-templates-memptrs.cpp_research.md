# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs.cpp`
Purpose: broader MS template member-pointer suite for both data and function member pointers. `ReadField` and `CallMethod` are instantiated over `S/M/V/U/O`, anonymous-union injected fields, virtual thunks, negative non-virtual offsets, and null member pointers. Integration role: verifies constant member-pointer encoding, thunk naming, and several documented MSVC quirks that Clang intentionally does or does not follow. Risk/study: virtual/non-primary-base cases are the main places where names become non-obvious.
