# Research: sources/llvm-project/llvm/lib/IR/MemoryModelRelaxationAnnotations.cpp

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/MemoryModelRelaxationAnnotations.cpp`
- Purpose: parser, serializer, combiner, and compatibility checker for MMRA (`MD_mmra`) metadata attached to memory-ordering-relevant instructions.
- Important symbols: `MMRAMetadata(MDNode*)` parses either a single tag tuple or a tuple of tag tuples into `(prefix, suffix)` pairs; `isTagMD()` validates the expected 2-string schema; `getTagMD()` / `getMD()` rebuild metadata; `combine()` keeps tags only for prefixes present in both inputs; `isCompatibleWith()` checks prefix-wise compatibility; `canInstructionHaveMMRAs()` gates supported instruction classes.
- Dependencies/configuration: depends on `Instruction` subclasses, `Metadata`, and the `LLVMContext::MD_mmra` metadata kind.
- Integration role: provides the semantic utility layer for passes that need to read, merge, or validate memory-model relaxation annotations.
- Risks: parsing is assert-based and not recoverable on malformed metadata; `hasTagWithPrefix()` and compatibility checks are linear in stored tag count; `combine()` always returns a tuple node, even if the result is empty.
- Study notes: the key semantic distinction is exact-tag matching within shared prefixes; prefixes act like independent annotation namespaces rather than simple flat labels.
