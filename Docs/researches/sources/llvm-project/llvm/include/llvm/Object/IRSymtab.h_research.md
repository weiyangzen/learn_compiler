# Research: sources/llvm-project/llvm/include/llvm/Object/IRSymtab.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/IRSymtab.h`
- Purpose: serialization format, builder, and reader for LLVM IR symbol tables, enabling linkers/LTO consumers to inspect bitcode symbols without loading full IR modules.
- Important symbols: `irsymtab::storage::*` defines the on-disk/in-buffer format (`Header`, `Module`, `Comdat`, `Symbol`, `Uncommon`, `Str`, `Range`); `irsymtab::build(...)` emits symbol/string tables; high-level `irsymtab::Symbol` decodes flags into LLVM concepts; `Reader` provides whole-file and per-module symbol iteration plus comdat/triple/source/dependent-library access; `readBitcode(...)` materializes `FileContents`.
- Dependencies: LLVM IR types (`Comdat`, `GlobalValue`), `SymbolicFile`, endian support, `BitcodeFileContents`/string-table infrastructure.
- Integration role: core metadata interchange between bitcode producers and symbol-resolution consumers, especially LTO/linker pipelines and `IRObjectFile`.
- Risks: format versioning is explicit (`Header::kCurrentVersion = 3`), and the comments warn consumers may need to rebuild tables when producer version differs; flag packing is dense and COFF-specific uncommon fields are optional, so readers must respect `FB_has_uncommon`.
- Study notes: study this as a compact object format in its own right. The separation between storage structs and high-level `Reader::SymbolRef` is the main design pattern.
