# Research: sources/llvm-project/clang/test/Modules/Inputs/ModuleDiags/has_errors.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/ModuleDiags/has_errors.h`
Defines `static void foo(void) { }` twice to force a redefinition error during module build/use. Role is error-propagation fixture. Risk/study: intentional brokenness.
