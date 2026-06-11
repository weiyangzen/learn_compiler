# Research: sources/llvm-project/llvm/include/llvm/Support/RISCVISAUtils.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/RISCVISAUtils.h`
- Purpose: shared RISC-V ISA extension ordering utilities for TableGen and runtime ISA parsing code.
- Key symbols: `AllStdExts`, `ExtensionVersion`, `compareExtension`, comparator `ExtensionComparator`, and `OrderedExtensionMap`.
- Dependencies/integration/risk: depends on `StringRef`, `map`, and `string`; only comparison and canonical ordering abstractions are visible here. Study note: use of an ordered `std::map` with a custom comparator means canonical extension ordering is part of data-structure semantics, not just a separate sort pass.
