# Research: sources/llvm-project/clang/test/CodeGen/attr-counted-by-void-ptr-gnu.c

Source group: `group-005752-f818df424cae`
Grouped report: `Docs/researches/groups/group-005752-f818df424cae_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-counted-by-void-ptr-gnu.c`
- Purpose: GNU C mode test for `counted_by`/`sized_by` on `void *`, validating that `void` arithmetic is treated as byte-based.
- Important symbols/configuration: `__counted_by` and `__sized_by` macros annotate `void *buf`; the run line uses `-std=gnu11`, which matters because `void *` arithmetic is a GNU extension.
- Dependencies: Expected IR uses `llvm.smax.i32` and zero-extension for nonnegative byte counts; pointer arithmetic is checked via `getelementptr inbounds i8`.
- Integration role: `test_counted_by_void` and `test_sized_by_void` verify that the dynamic size equals the raw count/size field, while `test_counted_by_int` shows the contrasting `count * sizeof(int)` behavior. `test_void_ptr_arithmetic` verifies byte-step GEP lowering.
- Risks: Frontend size rules for `void *` are mode-dependent. If GNU-mode byte semantics are lost, both dynamic-size results and pointer arithmetic ABI would change.
- Study notes: This file is a compact semantic contrast test: `void *` uses byte counts, typed pointers use scaled counts.
