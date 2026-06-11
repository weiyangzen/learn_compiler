# Research: sources/llvm-project/clang/test/PCH/types.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/types.c`
Consumer for `types.h`, checking many typedef forms after PCH load: address-space-qualified ints, complex, atomic, pointer and block-pointer types, arrays, vectors, function types, typedef chains, and `typeof`. The deliberate errors (`ASInt *` from plain `int`, `typeof_17` from struct literal) prove semantic type identity is preserved. Integration role is comprehensive type-node deserialization.
