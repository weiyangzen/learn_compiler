# Research: sources/llvm-project/clang/test/Driver/hip-spirv-translator-new-driver.c

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/hip-spirv-translator-new-driver.c`
Purpose: regression for a `--offload-new-driver`/`-save-temps` crash caused by identical input/output names in `clang-linker-wrapper`. Important check forbids the same file in both positions and expects a `.hipfb` output instead. Integration role: temporary-file naming correctness in offload linking.
