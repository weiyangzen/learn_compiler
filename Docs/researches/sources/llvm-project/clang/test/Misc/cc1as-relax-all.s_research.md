# Research: sources/llvm-project/clang/test/Misc/cc1as-relax-all.s

Source group: `group-005836-e5a8f6fca53e`
Grouped report: `Docs/researches/groups/group-005836-e5a8f6fca53e_research.md`

## `sources/llvm-project/clang/test/Misc/cc1as-relax-all.s`
- Purpose/integration: checks `-mrelax-all` causes relaxation of jumps in assembler object output, verified by final encodings.
- Risks/study notes: binary-encoding regression test; exact bytes matter.
