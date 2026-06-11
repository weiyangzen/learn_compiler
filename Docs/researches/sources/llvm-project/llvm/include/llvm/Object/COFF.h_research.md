# Research: sources/llvm-project/llvm/include/llvm/Object/COFF.h

Source group: `group-006224-f8d5e382f2b5`
Grouped report: `Docs/researches/groups/group-006224-f8d5e382f2b5_research.md`

## `sources/llvm-project/llvm/include/llvm/Object/COFF.h`
- Purpose: primary PE/COFF object model for LLVM object readers. It defines raw on-disk structs for DOS/PE/COFF headers, symbols, sections, relocations, load-config/TLS/resource/debug metadata, plus `COFFObjectFile` and typed iterators over imports/exports/base relocations/dynamic relocations/resources.
- Important symbols: `COFFSymbolRef` abstracts 16-bit vs bigobj 32-bit symbol tables; `coff_section::hasExtendedRelocations()` and `getAlignment()` encode section quirks; `coff_tls_directory::setAlignment()` mutates packed flag bits; `COFFObjectFile` caches pointers to parsed tables and exposes both generic `ObjectFile` overrides and COFF-specific accessors like `getRvaPtr`, `getDebugPDBInfo`, `getHybridObjectView`.
- Dependencies: `llvm/BinaryFormat/COFF.h` for constants/enums, `ObjectFile`/`Binary`/`Error` for object abstraction, `CVDebugRecord.h` for CodeView PDB records, `BinaryByteStream` and UTF conversion for resource parsing, `SubtargetFeature`/`Triple` for architecture reporting.
- Integration role: this is the format-specific backend used by tools such as objdump/readobj/linker-facing utilities. The friend iterator/reference classes depend on `COFFObjectFile` internals rather than reparsing buffers independently.
- Risks: heavy use of `reinterpret_cast` onto file contents means correctness depends on prior bounds/alignment checks in `initialize()` and `init*Ptr()`; many accessors `assert`/`llvm_unreachable` on malformed state; symbol/aux symbol interpretation is storage-class-sensitive and easy to misuse; hybrid ARM64EC/ARM64X behavior changes reported machine type when CHPE metadata is present.
- Study notes: follow the layered API from raw structs -> `COFFSymbolRef`/entry refs -> `COFFObjectFile`; pay attention to bigobj vs normal object branching and PE image-only tables versus relocatable-object fields.
