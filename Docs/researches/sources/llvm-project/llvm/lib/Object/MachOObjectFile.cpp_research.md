# Research: sources/llvm-project/llvm/lib/Object/MachOObjectFile.cpp

Source group: `group-006368-358036b78c57`
Grouped report: `Docs/researches/groups/group-006368-358036b78c57_research.md`

## `sources/llvm-project/llvm/lib/Object/MachOObjectFile.cpp`

Purpose: core Mach-O parser/adapter for LLVM `ObjectFile`. It validates headers/load commands, exposes sections/symbols/relocations, and decodes dyld metadata such as exports, bind/rebase opcodes, and chained fixups.

Important symbols/configuration:
- Low-level readers: `getStruct`, `getStructOrErr`, `getPtr`, `getSectionPtr`; all centralize bounds/endian handling.
- Constructor `MachOObjectFile::MachOObjectFile(...)` is the main validation pass. It parses the mach header, walks `ncmds`, records pointers to important load commands, builds `Sections`, `Libraries`, `BuildTools`, and rejects malformed/overlapping file regions through `MachOElement` + `checkOverlappingElement`.
- Load-command validators are granular: `checkSymtabCommand`, `checkDysymtabCommand`, `checkDyldInfoCommand`, `checkLinkeditDataCommand`, `checkThreadCommand`, `parseSegmentLoadCommand`, etc. Most enforce exact `cmdsize`, range checks, null-terminated embedded strings, and one-command-only rules.
- Symbol/section APIs implement the generic `ObjectFile` contract: `getSymbolName`, `getSymbolType`, `getSymbolFlags`, `getSectionName`, `getSectionContents`, `section_rel_begin/end`, `symbol_begin/end`, `getFileFormatName`, `getArchTriple`.
- Dyld metadata decoders:
  - `ExportEntry` traverses export tries non-recursively and validates trie structure, loops, ULEB fields, and re-export ordinals.
  - `MachORebaseEntry` and `MachOBindEntry` interpret dyld opcode streams and validate segment/offset state via `BindRebaseSegInfo`.
  - `MachOChainedFixupEntry`, `getChainedFixupsHeader`, `getChainedFixupsSegments`, `getDyldChainedFixupTargets` parse newer chained-fixup formats.
- Utility behavior includes `guessLibraryShortName`, dSYM bundle member discovery, Swift reflection section mapping, relocation kind naming, and debug-section classification.

Dependencies/integration:
- Depends heavily on `llvm/BinaryFormat/MachO.h` structs/constants, `ObjectFile`/`SymbolRef` abstractions, `DataExtractor`, `LEB128`, `Triple`, and LLVM error plumbing.
- This file is the bridge between raw Mach-O bytes and higher-level LLVM consumers like objdump, lldb, dsym readers, and link-time tooling.
- `ObjectFile::createMachOObjectFile` dispatches into this implementation by magic number.

Risks:
- Parsing is pointer-heavy and stateful; correctness relies on constructor-time validation being exhaustive before later accessors use `getStruct`/`assert`.
- Some paths still use fatal behavior (`getStruct`, `report_fatal_error`) instead of recoverable `Expected`, so malformed input can still hard-stop in some call paths.
- Chained fixups support is intentionally partial: big-endian chained fixups are rejected, and page-start multi-offset handling is noted as FIXME.
- Section-content recovery for malformed files is permissive in some getters (`getSectionSize`) but strict in constructor checks; consumers need to understand that distinction.

Study notes:
- Best reading order is constructor validation, then symbol/section APIs, then dyld/export/bind/rebase iterators.
- `BindRebaseSegInfo` is the key helper for translating dyld opcode state (`SegIndex`/`SegOffset`) into section/address semantics.
- Watch the distinction between classic relocations (`relocation_info`), dyld bind/rebase opcodes, export trie entries, and chained fixups; this file supports all four.
