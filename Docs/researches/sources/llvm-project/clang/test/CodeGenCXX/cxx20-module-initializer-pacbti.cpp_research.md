# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-initializer-pacbti.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx20-module-initializer-pacbti.cpp`
Purpose: ensures synthesized module initializer functions inherit PAC/BTI target attributes on ARM/AArch64. Important configuration is the `thumbv8.1m` and `aarch64` RUN lines with `+pacbti`, return-signing, and branch-target-enforcement flags; the checked symbol is `_ZGIW3foo`. Risk: this is target-attribute propagation coverage for generated init code, not ordinary function emission.
