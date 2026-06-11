# Research: sources/llvm-project/llvm/include/llvm-c/Object.h

Source group: `group-006149-3ba83ecd20c5`
Grouped report: `Docs/researches/groups/group-006149-3ba83ecd20c5_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Object.h`
- Purpose: C API for binary/object-file inspection and iteration across sections, symbols, and relocations.
- Important symbols/config: `LLVMBinaryType` classification enum; creation/lifetime APIs for `LLVMBinaryRef`; iterators for sections/symbols/relocations; accessor functions for names, sizes, addresses, contents, and relocation metadata; Mach-O universal-binary slice extraction; deprecated object-file aliases kept for compatibility.
- Dependencies/integration: depends on `Types.h`, `Visibility.h`, and `llvm/Config/llvm-config.h`; this is the main binary-introspection surface for tools that already operate on `LLVMMemoryBufferRef`.
- Risks/study notes: many APIs return shallow copies over backing buffers, so buffer lifetime remains the caller’s responsibility. The header mixes modern `LLVMBinaryRef` APIs with deprecated `LLVMObjectFileRef` entry points, which matters for compatibility-sensitive bindings.
