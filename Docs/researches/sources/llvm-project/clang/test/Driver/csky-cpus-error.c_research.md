# Research: sources/llvm-project/clang/test/Driver/csky-cpus-error.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/csky-cpus-error.c`
- Purpose: negative tests for unsupported CSKY `-mcpu` values and mismatch scenarios.
- Important config: rejects `-mcpu=generic1` and `-mcpu=generic -march=ck860`.
- Integration role: CPU-name validation coverage.
- Risk/study note: the diagnostics are generic “does not support” messages, so tests pin wording too.
