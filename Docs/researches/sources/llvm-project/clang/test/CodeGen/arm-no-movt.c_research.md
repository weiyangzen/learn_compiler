# Research: sources/llvm-project/clang/test/CodeGen/arm-no-movt.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-no-movt.c`
- Purpose: checks that the `+no-movt` target feature is reflected only when explicitly enabled.
- Important symbols/configuration: two `RUN` lines compile the same source for `thumbv7-apple-ios5`, once with `-target-feature +no-movt` and once without; `foo1` is just a minimal function to force attribute emission.
- Dependencies and integration role: this is a target-feature attribute test, not an instruction-selection test. `FileCheck` inspects function attribute bundles for `"target-features"="+armv7-a,+no-movt,+thumb-mode"` and verifies the default compile does not contain `+no-movt`.
- Risks: narrow but ABI-relevant because incorrect feature propagation would affect later codegen decisions. The test only proves emitted IR attributes, not backend instruction use.
- Study notes: the negative check is the real point here; `foo1` exists only to materialize attribute set `#0`.
