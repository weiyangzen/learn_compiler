# Research: sources/llvm-project/clang/test/Modules/codegen-extern-template.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/codegen-extern-template.h`
Purpose: template header declaring `foo`, `extern template int foo<int>();`, and inline `bar()`. Role: reproducer substrate for codegen/import behavior around extern templates. Risk: small but ABI-relevant.
