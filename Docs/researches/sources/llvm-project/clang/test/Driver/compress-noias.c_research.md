# Research: sources/llvm-project/clang/test/Driver/compress-noias.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compress-noias.c`
- Purpose: tests debug-section compression flag forwarding when using the external assembler (`-fno-integrated-as`).
- Important config: `-Wa,-compress-debug-sections`, `--compress-debug-sections=zlib`, paired positive/negative forms, and `-gz[=none|zlib|invalid]`.
- Integration role: assembler argument translation test for non-integrated-as toolchains.
- Risks/study notes: distinguishes raw `-Wa` passthrough from driver-generated `-gz` lowering; unsupported-value diagnostic wording is part of the contract.
