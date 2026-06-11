# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-error.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/rvv-error.c`
Purpose: verifies both successful lowering and missing-feature diagnostics for `__builtin_rvv_vsetvli`. The positive runs ensure codegen works with `+v` and also with only `+zve64x`; the negative run ensures the builtin is rejected without RVV base support.

Important symbols/configuration: the key symbol is `__builtin_rvv_vsetvli(1, 0, 0)`, expected to lower to `llvm.riscv.vsetvli.i64` then truncate to `i32`. The error check anchors on `needs target feature zve32x`.

Dependencies/integration role: this bridges frontend feature gating and backend intrinsic emission for one of the core RVV configuration builtins. It is a compact sanity check that `zve32x` is the minimum accepted feature set, not necessarily full `+v`.

Risks/study notes: this test fixes a specific diagnostic string, so wording changes in semantic checks can break it. It is useful for understanding that Clang models `vsetvli` as available under embedded-vector subsets, not only full vector profiles.
