# Research: sources/llvm-project/llvm/include/llvm/Support/RISCVAttributes.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/RISCVAttributes.h`
- Purpose: defines the RISC-V ELF attribute tag namespace and exported tag-name map accessor.
- Key symbols: `RISCVAttrs::getRISCVAttributeTags()`, `AttrType` enum values like `STACK_ALIGN`, `ARCH`, `UNALIGNED_ACCESS`, `ATOMIC_ABI`, and `RISCVAtomicAbiTag`.
- Dependencies/integration/risk: depends on generic ELF attribute support; this header is the symbolic schema used by attribute parsers/dumpers. Risk is standards drift: comments point to the psABI spec, so enum values must remain synchronized with external RISC-V definitions.
