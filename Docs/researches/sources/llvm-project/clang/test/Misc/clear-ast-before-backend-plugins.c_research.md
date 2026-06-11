# Research: sources/llvm-project/clang/test/Misc/clear-ast-before-backend-plugins.c

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/clear-ast-before-backend-plugins.c`
- Purpose/integration: verifies `-clear-ast-before-backend` is inhibited when an AST plugin is loaded/invoked, but allowed otherwise.
- Risks/study notes: integration point between memory-optimization behavior and plugin requirements for AST lifetime.
