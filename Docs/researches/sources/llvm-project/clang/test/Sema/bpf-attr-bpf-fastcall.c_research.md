# Research: sources/llvm-project/clang/test/Sema/bpf-attr-bpf-fastcall.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/bpf-attr-bpf-fastcall.c`
Purpose: BPF attribute applicability test for `bpf_fastcall`. `var` is an invalid target, `func_invalid` has illegal args, and `ptr1/ptr2` show blockless pointer assignment remains compatible. Integration role: protects the attribute’s scope to functions/function pointers without affecting ordinary type compatibility.
