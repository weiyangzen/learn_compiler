# Research: sources/llvm-project/clang/test/CodeGen/builtins-loongarch.c

Source group: `group-005757-3579f673420f`
Grouped report: `Docs/researches/groups/group-005757-3579f673420f_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-loongarch.c`
Purpose: tiny CodeGen test for the LoongArch builtin `__builtin_eh_return_data_regno`. It ensures the builtin folds to the expected hard register numbers used by exception-handling return paths.

Important symbols/configuration: two `RUN` lines cover both `loongarch32` and `loongarch64`, with `-disable-O0-optnone` and `opt -passes=mem2reg` to simplify the emitted IR. The sole function `test_eh_return_data_regno` stores the builtin results into a `volatile int res`, and `FileCheck` expects volatile stores of `4` and `5`.

Dependencies/integration role: this validates Clang’s target-specific builtin constant evaluation for LoongArch EH ABI register numbering, independent of optimization level noise.

Risks: coverage is minimal: only indices `0` and `1` are tested, and only via constant stores after mem2reg cleanup. There is no negative coverage for out-of-range indices in the visible file.

Study notes: the use of `volatile` is deliberate; it forces the constants to remain observable in IR so the test can match them directly.
