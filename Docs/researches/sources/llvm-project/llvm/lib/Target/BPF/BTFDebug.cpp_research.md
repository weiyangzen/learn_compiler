# Research: sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.cpp

Source group: `group-006495-89171e2e578e`
Grouped report: `Docs/researches/groups/group-006495-89171e2e578e_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BTFDebug.cpp`
Purpose: full BPF BTF/.BTF.ext generator, spanning type lowering, string-table management, func/line/field-reloc emission, and CORE patching. Key symbols: the `BTFType*` hierarchy, `BTFDebug::visitTypeEntry` recursion, `processGlobals`, `processDISubprogram`, `genBTFTypeTags`, `emitBTFSection`, `emitBTFExtSection`, and `InstLower`; it depends on LLVM DI metadata, MC streaming, ELF sections, and BPF CORE attrs. Integration role: this is the backend bridge from LLVM debug/IR metadata to loadable kernel-facing BTF and reloc records. Risks/study: forward-decl fixups are name-based, patch-immediate parsing is encoded in global names/attrs, file loading disables sandboxing for source capture, and many correctness paths hinge on `completeType` ordering plus BTF width/range assumptions.
