# Research: sources/llvm-project/clang/test/Driver/compress-zstd.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compress-zstd.c`
- Purpose: checks successful `-gz=zstd` lowering with zstd-enabled builds.
- Important config: target coverage for Linux and FreeBSD, both `cc1`/`cc1as` and assembler argument checks for `--compress-debug-sections=zstd`.
- Integration role: positive-path complement to the unavailable-compression test.
- Risk/study note: minimal but ABI-tooling relevant because compressed debug section format is toolchain-visible.
