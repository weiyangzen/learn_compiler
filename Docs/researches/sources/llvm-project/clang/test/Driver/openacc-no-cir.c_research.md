# Research: sources/llvm-project/clang/test/Driver/openacc-no-cir.c

Source group: `group-005814-f3bf1114224a`
Grouped report: `Docs/researches/groups/group-005814-f3bf1114224a_research.md`

## `sources/llvm-project/clang/test/Driver/openacc-no-cir.c`
- Purpose: verifies Clang warns that OpenACC has no runtime effect unless CIR is enabled.
- Important configuration: `-fopenacc` alone warns; adding `-fclangir` before or after suppresses the warning.
- Dependencies/integration: feature gating between OpenACC parsing and CIR codegen pipeline.
- Risks/study notes: this is a policy/UX test for partially implemented support.
