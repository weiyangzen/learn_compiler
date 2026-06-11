# Research: sources/llvm-project/clang/test/CodeGen/bpf-attr-bpf-fastcall-1.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-attr-bpf-fastcall-1.c`
Purpose: verifies propagation of the `bpf_fastcall` attribute to function declarations, function-pointer globals, and call sites. `test`, `ptr`, and `foo` are checked so both direct and indirect calls carry the `"bpf_fastcall"` call attribute, while the declaration has the function attribute. Integration role: ensures the frontend preserves BPF-specific calling-convention metadata in IR. Risk/study note: indirect calls are the easy place to drop the attribute accidentally.
