# Research: sources/llvm-project/clang/test/Preprocessor/preprocess-pragma-cpp-output.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/preprocess-pragma-cpp-output.c`
Purpose: verifies pragma handling when parsing source normally versus parsing already-preprocessed output. It documents the mismatch between preprocessor output and parser-side macro handling for pragmas.

Important symbols/configuration: `#define FACTOR 4` and `#pragma unroll FACTOR` are the core case. The `CHECK` line expects the preprocessor output to preserve `FACTOR`, while syntax-only parsing of both raw C and `cpp-output` must still accept the directive.

Dependencies/integration role: covers interaction between preprocessing, pragma parsing, and `-x cpp-output`. It explains why preserving macro definitions with `-dD` may be needed to round-trip preprocessed code containing pragmas.

Risks/study notes: this file is more about documented behavior than pure success/failure. It is useful for understanding that pragma macro expansion is not modeled the same way as ordinary token expansion in emitted preprocessor output.
