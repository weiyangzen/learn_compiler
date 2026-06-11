# Research: sources/llvm-project/clang/test/CodeGenCXX/apple-kext-guard-variable.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/apple-kext-guard-variable.cpp`
- Purpose: Diagnostic test for Apple kext mode forbidding static local initialization that would require guard variables.
- Key points: `static int y = 0;` is fine, while `static int x = foo();` must be rejected with the expected error because kernel mode lacks guard-variable support. Study note: no IR is checked; the behavior is compile-time rejection.
