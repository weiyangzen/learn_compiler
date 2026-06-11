# Research: sources/llvm-project/clang/test/Modules/codegen-extern-template.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/codegen-extern-template.cpp`
Purpose: codegen regression for explicit instantiation overriding an `extern template` declaration imported from a module header. Dependency: `codegen-extern-template.h`. Role: ensures emitted IR contains a real weak definition for `foo<int>`. Risk: focused on symbol emission.
