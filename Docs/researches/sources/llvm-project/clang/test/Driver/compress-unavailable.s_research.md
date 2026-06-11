# Research: sources/llvm-project/clang/test/Driver/compress-unavailable.s

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/compress-unavailable.s`
- Purpose: verifies warnings when requested compression backend support is unavailable in integrated assembler builds.
- Important config: `-gz`, `-gz=zstd`, `-gz=none`, conditional `%if !zlib` / `%if !zstd`, `NOWARN-NOT` and warning checks.
- Integration role: build-feature-gated diagnostics test.
- Risk/study note: behavior depends on build-time zlib/zstd availability, so the lit conditionals are essential context.
