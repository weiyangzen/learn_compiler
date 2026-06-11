# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-func-attr-target.c

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-func-attr-target.c`
- Purpose: positive test for RISC-V function `target(...)` attributes and resulting IR function attributes.
- Important symbols/config: covers default attributes, CPU+tune+arch combinations, additive extension strings, full arch overrides, and per-function enabling of `zve32x/zve32f/zve64d/+v`.
- Dependencies: `<riscv_vector.h>`; `FileCheck` matches attribute bundles such as `"target-features"`, `"target-cpu"`, `"tune-cpu"`.
- Integration role: validates feature merging/subtraction from command-line defaults, feature implication expansion (`+v` implies multiple `zve*`/`zvl*`), and per-function builtin availability.
- Risks: attribute strings are long and order-sensitive enough to be brittle; changes in implied-feature sets will ripple widely.
- Study notes: especially useful for understanding how negative global features like `-zbb`, `-zfa`, `-relax` are preserved when function attributes override arch.
