# Research: sources/llvm-project/clang/test/Driver/amdgpu-multilib.yaml

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/amdgpu-multilib.yaml`
Purpose: combined lit test and multilib config schema sample for AMDGPU. The YAML defines `MultilibVersion`, an exclusive `build-type` group, variants `debug`, `release`, and `noexcept`, and a custom flag namespace; the surrounding RUN lines verify directory selection, layering, `-print-multi-directory`, `-print-multi-lib`, exclusivity, and invalid-flag diagnostics. Integration role: tests the generic multilib-selection engine with a GPU target. Risk: both parser schema and selection policy are encoded here, so format or semantics changes can break many checks at once.
