# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-arr.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-arr.c`
Purpose: tests `__attribute__((preserve_static_offset))` on BPF for array-member access. `struct foo` is marked `__ctx`, and `arr_access` should call `llvm.preserve.static.offset` before ordinary GEPs to `b[2].a`. Integration role: preserves static offset provenance for later BPF transformations while keeping normal IR addressing. Risk/study note: the intrinsic wraps the base pointer once, not every subaccess.
