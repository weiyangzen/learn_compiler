# Research: sources/llvm-project/clang/test/Sema/aarch64-sme-streaming-nonstreaming-vl-checks.c

Source group: `group-006043-630661faf3ea`
Grouped report: `Docs/researches/groups/group-006043-630661faf3ea_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sme-streaming-nonstreaming-vl-checks.c`
Purpose: tests diagnostics for passing or returning VL-dependent SVE values across streaming/non-streaming boundaries, with and without explicit vscale mismatches.

Important symbols/configuration: two RUN modes use different `-verify` prefixes. Without vscale flags, mismatches produce warnings about possible UB at runtime. With explicit `-mvscale-min/max` and `-mvscale-streaming-min/max`, the same cases become hard errors for streaming vs non-streaming callers and specialized warnings for streaming-compatible callers.

Dependencies/integration: depends on SME/SVE attributes but only declarations of the called functions are present. It validates diagnostic severity and wording changes driven by compile-time vector-length knowledge.

Risks/study notes: this file captures policy evolution around VL-dependent ABI hazards. Streaming-compatible functions are treated specially because their mode at call time can vary.
