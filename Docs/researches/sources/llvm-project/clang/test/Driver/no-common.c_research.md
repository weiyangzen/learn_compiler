# Research: sources/llvm-project/clang/test/Driver/no-common.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/no-common.c`
- Purpose: validates default non-`-fcommon` behavior and last-option precedence.
- Important configuration: default and explicit `-fno-common` emit no `-fcommon`; trailing `-fcommon` restores it.
- Dependencies/integration: frontend option forwarding for Itanium ABI triples.
- Risks/study notes: concise regression for the post-GCC10 default model.
