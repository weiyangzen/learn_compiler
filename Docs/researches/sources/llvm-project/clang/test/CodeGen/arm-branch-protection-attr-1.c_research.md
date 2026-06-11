# Research: sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-1.c

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-branch-protection-attr-1.c`
Purpose: tests function-level `target("branch-protection=...")` overrides. Important cases are `none`, `standard`, `bti`, `pac-ret`, `pac-ret+b-key`, and `pac-ret+leaf`, with checks on emitted function attributes like `"branch-target-enforcement"` and `"sign-return-address"="all|non-leaf"`. Integration is with Clang’s target-attribute parser and IR attribute emission; risk is canonicalization/order bugs when per-function attributes interact with global branch-protection flags.
