# Research: sources/llvm-project/clang/test/Preprocessor/user_defined_system_framework.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/user_defined_system_framework.c`
Purpose: checks that a framework found via `-F %S/Inputs` is treated as a system header. The test includes `<TestFramework/TestFramework.h>` under `-Wsign-conversion` and expects no diagnostics. Dependency is on the test framework header in Inputs. Integration role is header-search classification and warning suppression.
