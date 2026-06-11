# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-bitfield.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-bitfield.c`
Purpose: same feature for a bitfield lvalue store. `lvalue_bitfield` on `struct foo { unsigned a:1; } __ctx;` must first call `llvm.preserve.static.offset`, then perform the usual load-mask-or-store sequence. Integration role: ensures static-offset preservation composes with bitfield lowering. Risk/study note: bitfields are a good stress case because access is not a simple GEP+store.
