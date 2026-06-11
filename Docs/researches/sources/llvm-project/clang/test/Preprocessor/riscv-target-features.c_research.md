# Research: sources/llvm-project/clang/test/Preprocessor/riscv-target-features.c

Source group: `group-006029-2ffc6de8778f`
Grouped report: `Docs/researches/groups/group-006029-2ffc6de8778f_research.md`

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features.c`
Purpose: this is the main RISC-V predefine conformance matrix. It checks default absence for a very large set of base, standard, vector, crypto, supervisor, vendor, and experimental extensions; then positively checks enablement, aliases, implied macros, grouped macros (`zk`, `zkn`, `zks`, `zvkn`, `zvks`), ABI-dependent macros, vector metadata (`__riscv_v_elen`, `__riscv_v_min_vlen`), misalignment policy macros, and experimental gating via `-menable-experimental-extensions`. Dependencies are extensive: target triple, `-march`, `-mabi`, `-mcpu`, strict-align flags, and extension version syntax. Integration role is effectively a spec for Clang’s RISC-V predefine surface; risk is maintenance burden and overlapping semantics, but it is the authoritative regression net in this subset.
