# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vnclip-out-of-range.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vnclip-out-of-range.c`
- Purpose: Frontend negative test that `vnclip` builtins reject an out-of-range immediate argument value `5`, with expected valid range `[0, 3]`.
- Symbols/config: Syntax-only `-verify` run with `riscv64` plus `+f +d +v +zfh +zvfh`; covers base, masked, and policy-suffixed variants (`_m`, `_tu`, `_tum`, `_tumu`, `_mu`) for `i32m1`.
- Integration/risk/study: This is semantic checking only, not codegen. The visible matrix suggests the immediate is a tightly constrained builtin control operand; only one type family is exercised here, so wider coverage must live elsewhere.
