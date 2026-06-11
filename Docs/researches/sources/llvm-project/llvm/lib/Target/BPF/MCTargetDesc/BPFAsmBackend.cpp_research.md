# Research: sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFAsmBackend.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/MCTargetDesc/BPFAsmBackend.cpp`
Purpose: assembler backend for BPF fixup application, nop emission, and object-writer creation. Key symbols: `BPFAsmBackend::applyFixup`, `getFixupKindInfo`, `writeNopData`, and factory functions for little/big endian. Integration role: converts MC fixups into final encoded branch/call/immediate fields and defines an 8-byte nop encoding. Risks/study: `(Value - 8) / 8` scaling is central to BPF PC-relative semantics, and endian-specific immediate placement is easy to get wrong.
