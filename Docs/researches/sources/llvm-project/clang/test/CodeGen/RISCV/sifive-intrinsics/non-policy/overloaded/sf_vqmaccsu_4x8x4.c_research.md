# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_4x8x4.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: mixed signed/unsigned overloaded quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccsu.4x8x4.*`, policy immediate `3`.

Dependencies/integration role:
- Extends the `su` signedness matrix to the alternate tensor shape.

Risks:
- Same signedness ambiguity as above, plus possible confusion with `qmqaccu`/`qmqaccus` siblings.

Study notes:
- Read alongside the pure-signed and pure-unsigned `4x8x4` files to isolate signedness-only differences.
