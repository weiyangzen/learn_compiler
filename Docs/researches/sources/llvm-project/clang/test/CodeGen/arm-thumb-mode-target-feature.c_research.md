# Research: sources/llvm-project/clang/test/CodeGen/arm-thumb-mode-target-feature.c

Source group: `group-005749-4af066952a2d`
Grouped report: `Docs/researches/groups/group-005749-4af066952a2d_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-thumb-mode-target-feature.c`
Purpose: verifies the per-function `target("thumb-mode")` and `target("no-thumb-mode")` attributes, both when the TU default is Thumb and when it is ARM. `t1`, `t2`, and `t3` are chosen to show inherited mode, explicit disable, and explicit enable.

Dependencies/integration: mixes `%clang_cc1` and driver-level `%clang -mthumb` runs, so it covers both cc1 defaults and driver flag plumbing. Study note: the key invariant is that function attributes can override TU mode, and the test checks exact `"target-features"` mutations rather than instruction selection.
