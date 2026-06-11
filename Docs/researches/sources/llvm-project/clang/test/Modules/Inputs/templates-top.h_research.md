# Research: sources/llvm-project/clang/test/Modules/Inputs/templates-top.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/templates-top.h`
Purpose: shared template base layer. Key symbols: `Vector`, `List`, `Outer`, `ExplicitInstantiation`, `DelayUpdates`, `OutOfLineInline`, `EmitDefaultedSpecialMembers::*`, `WithUndefinedStaticDataMember`, `WithAttributes`. Role: imported foundation for left/right merge tests. Risks/study notes: includes non-trivial/trivial special-member patterns and attribute-bearing templates that matter to codegen and ODR checks.
