# Research: sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-lvalue.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-preserve-static-offset-lvalue.c`
Purpose: same feature for a simple field store. `lvalue` should call `llvm.preserve.static.offset`, GEP to `a`, then store `42`. Integration role: baseline coverage for non-bitfield lvalue access. Risk/study note: simplest preserve_static_offset example.
