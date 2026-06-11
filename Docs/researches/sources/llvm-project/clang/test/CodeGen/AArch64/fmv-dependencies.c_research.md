# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-dependencies.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-dependencies.c`
Purpose: documents and tests dependency expansion for AArch64 FMV `target_version` features and their mangled names.
Important symbols/configuration: many overloaded `fmv(void)` definitions, one per feature, plus `default` and `caller()`. Checks inspect both generated symbol names like `@fmv._Maes` and expanded `"target-features"` attribute sets.
Dependencies/integration role: validates that each FMV feature pulls in the required LLVM target features, such as `aes -> +aes,+fp-armv8,+neon` or SVE-family features adding `+fullfp16,+sve`.
Risks/study notes: very sensitive to ACLE dependency rules and mangling policy. This file is a compact map from source FMV feature names to backend feature closures.
