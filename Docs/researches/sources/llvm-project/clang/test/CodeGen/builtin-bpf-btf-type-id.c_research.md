# Research: sources/llvm-project/clang/test/CodeGen/builtin-bpf-btf-type-id.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-bpf-btf-type-id.c`
Purpose: verifies `__builtin_btf_type_id` lowers to `llvm.bpf.btf.type.id` with the right kind codes and attached debug type metadata. `test1`/`test2` cover `int` and `int*`; `test3` covers direct struct and typedef’d struct expressions. Integration role: ties BPF type-ID generation to DWARF/BTF metadata identity. Risk/study note: the `!llvm.preserve.access.index` attachment carries the chosen type node, which is the real payload here.
