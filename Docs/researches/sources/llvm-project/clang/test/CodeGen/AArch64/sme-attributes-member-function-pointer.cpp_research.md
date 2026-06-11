# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme-attributes-member-function-pointer.cpp

Source group: `group-005113-197c29512b35`
Grouped report: `Docs/researches/groups/group-005113-197c29512b35_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme-attributes-member-function-pointer.cpp`
- Purpose: verifies that SME-related function-type attributes survive through C++ member-function pointers and appear on indirect call sites.
- Important symbols: member pointer parameters annotated with `__arm_streaming`, `__arm_streaming_compatible`, `__arm_in/out/preserves`, and `__arm_agnostic`; enclosing function has `__arm_new("za", "zt0")`.
- Dependencies/integration: compiled as C++20 with `+sme +sme2`; `FileCheck` matches callsite attribute bundles such as `"aarch64_pstate_sm_enabled"` and `"aarch64_inout_za"`.
- Risks/study notes: this is a type-system regression guard; study the distinction between attributes carried by the pointee type versus the caller’s own SME state.
