# Research: sources/llvm-project/clang/test/CodeGen/cfi-check-fail-attrs.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-check-fail-attrs.c`
- Purpose: checks target feature propagation onto synthesized `__cfi_check_fail`.
- Important symbols/configuration: `aarch64-unknown-linux`, `-fsanitize-cfi-cross-dso`, and `-target-feature +reserve-x18`.
- Dependencies/integration: ensures generated `weak_odr hidden void @__cfi_check_fail` carries `"target-features"="+reserve-x18"`.
- Risks/study notes: important for AArch64 platforms where reserved registers are ABI-sensitive; the test is about emitted helper attributes, not call-site behavior.
