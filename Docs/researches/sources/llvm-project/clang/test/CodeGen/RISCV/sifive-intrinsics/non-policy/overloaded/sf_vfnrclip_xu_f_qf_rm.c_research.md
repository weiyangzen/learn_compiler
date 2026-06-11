# Research: sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c

Source group: `group-005715-c73a1c56bac5`
Grouped report: `Docs/researches/groups/group-005715-c73a1c56bac5_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: explicit-rounding-mode version of the unsigned overloaded narrowing-clip tests.

Important symbols/configuration:
- Literal RM `2` is threaded into every expected intrinsic call.
- Masked variants still encode non-policy mask behavior with trailing immediate `3`.

Dependencies/integration role:
- Completes the overloaded API matrix: signed/unsigned and implicit/explicit RM.

Risks:
- Same scalar-argument ordering hazard as the signed `_rm` file.
- Because all functions are near-identical structurally, maintenance errors can hide until backend renaming or header regeneration.

Study notes:
- Best read as a delta against the previous file: only RM handling differs.
