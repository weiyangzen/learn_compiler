# Research: sources/llvm-project/clang/test/Sema/builtins-mips-features.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-mips-features.c`
Purpose: negative target-feature checks for MIPS DSP, DSP R2, and MSA builtins. Symbols include `__builtin_mips_addu_qb`, `lwx`, `absq_s_qb`, `subuh_r_qb`, and `__builtin_msa_*`; each must emit a “please use -m…” diagnostic on a plain `mips64` triple. Integration role: availability gating for MIPS ASE-specific builtins. Study note: this file is a clean example of feature-name-specific diagnostic wording.
