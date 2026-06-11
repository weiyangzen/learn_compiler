# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettn.c

Source group: `group-005709-9e421df9500a`
Grouped report: `Docs/researches/groups/group-005709-9e421df9500a_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-sifive/non-policy/non-overloaded/sf_vsettn.c`
- Purpose: Configuration builtin lowering coverage for `sf_vsettn`.
- Symbols/config: Requires `+xsfmmbase +zve64x`; wrappers lower to `llvm.riscv.sf.vsettnt.i64`, not a separately named `vsettn` intrinsic.
- Integration/risk/study: The builtin/intrinsic naming mismatch is the notable study point here. If behavior diverges between `vsettn` and `vsettnt`, this aliasing pattern is where confusion is most likely.
