# Research: sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-2.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-2.c`
Purpose: validates `-mbranch-protection=` driver/frontend plumbing on Armv8.1-M. It checks both per-function attributes on `foo` and module flags such as `!"branch-target-enforcement"` and `!"sign-return-address-all"`, distinguishing `none`, `pac-ret`, `pac-ret+leaf`, and `bti`. Study note: this file is about consistency between function attrs and module metadata, so it is useful for tracking bugs where one is emitted without the other.
