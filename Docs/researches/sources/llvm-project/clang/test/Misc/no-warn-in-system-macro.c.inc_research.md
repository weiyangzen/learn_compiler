# Research: sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c.inc

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c.inc`
- Purpose/integration: helper system-header macro implementing `isnan` through size-based dispatch.
- Risks/study notes: intentionally macro-heavy to trigger potential promotion warnings from system context.
