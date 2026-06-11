# Research: sources/llvm-project/clang/test/Sema/bpf-attr-preserve-access-index.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bpf-attr-preserve-access-index.c`
Purpose: C-mode BPF `preserve_access_index` attribute validation. Important symbols include valid tagged structs/unions (`t1`, `t2`, `t4`), bad-arity form `__err_reloc__`, invalid applications to vars/types/qualifiers, and access expressions in `valid3/valid4`. Integration role: anchors BPF CO-RE metadata eligibility to record types only; study note: direct member access shape matters for later relocation generation.
