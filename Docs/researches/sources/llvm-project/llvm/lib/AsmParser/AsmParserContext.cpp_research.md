# Research: sources/llvm-project/llvm/lib/AsmParser/AsmParserContext.cpp

Source group: `group-006263-967d2b541f9c`
Grouped report: `Docs/researches/groups/group-006263-967d2b541f9c_research.md`

## `sources/llvm-project/llvm/lib/AsmParser/AsmParserContext.cpp`
- Purpose: implements `AsmParserContext` lookups between parsed IR objects and source locations, in both directions.
- Important symbols:
  - `getFunctionLocation`, `getBlockLocation`, `getInstructionOrArgumentLocation` return `std::optional<FileLocRange>` from forward maps.
  - `getFunctionAtLocation`, `getBlockAtLocation`, `getInstructionOrArgumentAtLocation`, `getValueReferencedAtLocation` query inverse location indexes by either `FileLocRange` or single `FileLoc`.
  - `addFunctionLocation`, `addBlockLocation`, `addInstructionOrArgumentLocation` insert into both forward maps and inverse interval maps; `addValueReferenceAtLocation` only populates the inverse reference map.
  - `getInstructionOrArgumentLocation` and `addInstructionOrArgumentLocation` assert the `Value*` is an `Instruction` or `Argument`.
- Dependencies: relies on declarations/types from `llvm/AsmParser/AsmParserContext.h`, LLVM IR classes (`Function`, `BasicBlock`, `Instruction`, `Argument`, `Value`), and inverse interval-like containers exposing `find`, `lookup`, `insert`, `stop`, and dereference.
- Integration role: this is parser-side source mapping support for `.ll` parsing, likely used by diagnostics, editor tooling, or source-to-IR correlation after parsing.
- Risks:
  - Range lookups assume `Query.Start` lands in the correct stored interval and then only verify `It.stop() <= Query.End`; correctness depends on `FileLocRange` end semantics and inverse-map behavior.
  - `addValueReferenceAtLocation` always returns `true` and does not mirror the duplicate-check pattern used by the other adders.
  - Assertions enforce value kind only in debug builds.
- Study notes: read this together with the header to understand the exact container types and `FileLocRange` inclusivity/exclusivity rules; the implementation itself is intentionally thin and data-structure driven.
