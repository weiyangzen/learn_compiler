# Research: sources/llvm-project/clang/test/Driver/print-libgcc-file-name-clangrt.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-libgcc-file-name-clangrt.c`
Purpose: verifies `-print-libgcc-file-name` honors `-rtlib=compiler-rt`. Important knobs are target triples, `--sysroot`, `-resource-dir`, optional `--gcc-toolchain`, and per-target/per-arch resource layouts; every check expects `libclang_rt.builtins.a`. Integration role: ensures libgcc-compatible queries are redirected to compiler-rt builtins on many targets, including bare-metal RISC-V. Risk/study note: target-to-runtime path mapping is the brittle part, not the archive basename.
