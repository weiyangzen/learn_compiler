# Research: sources/llvm-project/clang/test/Driver/baremetal-multilib-exclusive-group.yaml

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-exclusive-group.yaml`
- Purpose: tests exclusive-group resolution when multiple variants match.
- Key coverage: non-exclusive variants always layer, variants in different exclusive groups both survive, and only the last match within one shared exclusive group is selected.
- Dependencies/integration: `Groups`, `Variants`, and a `Mappings` rule that causes several target spellings to co-match.
- Risks/study notes: ordering is semantically meaningful; changing “last wins” behavior would alter the include path stack this file expects.
