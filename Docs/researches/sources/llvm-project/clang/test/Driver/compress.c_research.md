# Research: sources/llvm-project/clang/test/Driver/compress.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compress.c`
- Purpose: integrated-assembler variant of debug-section compression tests.
- Important config: same space as `compress-noias.c` but with `-fintegrated-as`; checks `-gz`, explicit `=none|zlib`, multiple targets, and invalid value rejection.
- Integration role: ensures driver and IAS agree on compression option spelling and default lowering.
- Risk/study note: compares both front-end and assembler spellings; target-specific accepted forms matter.
