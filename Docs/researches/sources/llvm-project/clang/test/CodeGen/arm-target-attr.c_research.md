# Research: sources/llvm-project/clang/test/CodeGen/arm-target-attr.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-target-attr.c`
Purpose: regression test for `__attribute__((target("arm")))` and `__attribute__((target("thumb")))` on Darwin ARM/Thumb triples. It checks emitted LLVM function attributes, specifically that `"target-features"` contains `-thumb-mode` for `test_target_arm` and `+thumb-mode` for `test_target_thumb`, with both positive and negative `FileCheck` assertions.

Dependencies/integration: driven entirely by `%clang_cc1 -emit-llvm` and `FileCheck`; no runtime behavior. Study note: this is a narrow ABI/codegen guard around per-function mode selection, and the paired `CHECKNEG-NOT` lines are the real regression traps if feature string assembly changes.
