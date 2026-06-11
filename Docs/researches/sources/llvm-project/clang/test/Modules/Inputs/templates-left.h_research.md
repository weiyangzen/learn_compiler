# Research: sources/llvm-project/clang/test/Modules/Inputs/templates-left.h

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/templates-left.h`
Purpose: one side of a mirrored template-definition merge corpus. Key symbols: forward declarations, `List<bool>`, `N::Set`, `pendingInstantiationEmit`, `ExplicitInstantiation`, `DelayUpdates`, inline helpers, attributes/static member access. Dependency: `@import templates_top`. Role: tests merging of repeated declarations/definitions from different imports. Risks: many intentionally duplicated entities; meaning is in cross-file comparison.
