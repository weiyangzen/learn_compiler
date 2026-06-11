# Research: sources/llvm-project/clang/test/Sema/aarch64-sve-alias-attribute.c

Source group: `group-006044-de2726807dbd`
Grouped report: `Docs/researches/groups/group-006044-de2726807dbd_research.md`

## `sources/llvm-project/clang/test/Sema/aarch64-sve-alias-attribute.c`
- Purpose: verifies `__clang_arm_builtin_alias` accepts an SVE builtin alias on an inline declaration in OpenMP target-device mode.
- Key symbols/config: `RUN` uses `-target-feature +sve -fopenmp-is-target-device -fopenmp`; the declaration aliases to `__builtin_sve_svabd_n_f64_m`.
- Integration role: ensures attribute parsing/name resolution works for AArch64 SVE builtins in device compilation contexts.
- Risks/study notes: tiny smoke test only; it does not exercise call lowering or overload behavior.
