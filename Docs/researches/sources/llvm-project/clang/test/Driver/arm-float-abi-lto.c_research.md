# Research: sources/llvm-project/clang/test/Driver/arm-float-abi-lto.c

Source group: `group-005805-ac50b339b52f`
Grouped report: `Docs/researches/groups/group-005805-ac50b339b52f_research.md`

## `sources/llvm-project/clang/test/Driver/arm-float-abi-lto.c`
Purpose: verifies that hard-float ABI information survives full and ThinLTO optimization so libcalls such as `fprintf`/`printf` can be optimized to `fwrite`/`putchar` without generating `llvm.trap`. Important symbols are `fn`, `fwrite`, `putchar`, `otherfn`, and macros `CALL_LIB`/`DEFINE_LIB`; dependencies include `%clang`, `llvm-lto2`, and `llvm-dis`; study note: this is an integration test across frontend ABI lowering and LTO call rewriting, not just driver parsing.
