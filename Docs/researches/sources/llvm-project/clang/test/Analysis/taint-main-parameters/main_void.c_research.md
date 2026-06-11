# Research: sources/llvm-project/clang/test/Analysis/taint-main-parameters/main_void.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/main_void.c`
Purpose: confirms `int main(void)` does not trigger taint-origin behavior for absent startup parameters. Expected output is no diagnostics despite string operations and `system(cmd)` because no source taint is introduced. Integration role: the control case for the main-parameter taint feature. Study note: useful baseline against the `argv`/`envp` variants.
