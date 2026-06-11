# Research: sources/llvm-project/clang/test/ParserOpenACC/disabled.c

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/ParserOpenACC/disabled.c`
- Purpose: checks the warning shown when OpenACC pragmas appear without OpenACC support enabled.
- Key details: `#pragma acc foo bar baz blitz.` yields `-Wsource-uses-openacc` warning.
- Integration/risk/study notes: feature-detection warning path.
