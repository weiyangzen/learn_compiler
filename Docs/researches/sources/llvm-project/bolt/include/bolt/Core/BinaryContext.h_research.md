# Research: sources/llvm-project/bolt/include/bolt/Core/BinaryContext.h

## Purpose
`BinaryContext` is the central state object for a BOLT binary rewrite. It owns or indexes sections, functions, symbols, jump tables, target MC infrastructure, DWARF/debug state, runtime library state, relocation state, segment information, and global rewrite options/signals.

## Important APIs/Data Structures
Top-level types include `SegmentInfo`, `MarkerSymType`, `MemoryContentsType`, `FilterIterator`, `BOLTError`, and `JournalingStreams`. The context tracks sections with `SectionSetType`, `AddressToSectionMapType`, `NameToSectionMapType`, and `SectionRefToBinarySection`; functions with `std::map<uint64_t, BinaryFunction>`, `OutputFunctions`, and `InjectedBinaryFunctions`; data symbols with `GlobalSymbols` and `BinaryDataMap`; and jump tables with `std::map<uint64_t, JumpTable *>`.

Important APIs include `createBinaryContext`, target initialization, binary function lookup/creation, jump table creation/analysis, symbol/data registration, section registration and lookup, relocation registration/removal, fragment registration, debug preprocessing, emitted-size calculation, instruction printing/sizing, streamer/object-writer creation, and IO address map access.

## Control Flow
Creation builds target-specific MC components and stores the input filename, triple, DWARF context, symbol pool, and journaling streams. Rewrite setup registers sections, symbols, binary data, functions, relocations, jump tables, and segment metadata. Disassembly and analysis query target helpers and memory contents through this context. Emission uses section/function order, output addresses, streamer creation, and the optional address map. Post-processing updates symbol tables, debug info, fragments, and relocation state.

## Dependencies
This file binds together many BOLT core headers: `AddressMap`, `BinaryData`, `BinarySection`, `DebugData`, `DynoStats`, `JumpTable`, `MCPlusBuilder`, and `RuntimeLibrary`. LLVM dependencies include ADT containers, DWARF, MachO/ELF support, ORC symbol strings, MC target components, disassemblers/streamers/writers, `Triple`, `RWMutex`, and raw streams.

## Integration Points
Almost every BOLT core type integrates through `BinaryContext`. `BinaryFunction` uses it for symbols, target instruction utilities, code sizing, sections, DWARF, and relocation handling. `BinarySection` registration and lookup are owned here. `AddressMap` is stored here after output mapping parse. Build/runtime integration uses runtime-library variables configured by CMake and exposed through `RuntimeLibrary`.

## Risks
The class is large and stateful, so ordering matters: target initialization, section registration, symbol registration, disassembly, CFG construction, and emission have implicit sequencing. Some maps store raw pointers and require lifecycle discipline. MC components are not all thread-safe; the file provides mutexes and independent emitter creation, but callers must use them correctly. Section/name lookup can be ambiguous because binaries may contain duplicate section names.

## Test/Build Signals
Build signals include successful compilation of target-specific MC setup and users of `createBinaryContext`. Runtime signals include valid section/function lookup, successful disassembly, correct relocation handling, correct emitted-size calculation, debug preprocessing without fatal `BOLTError`, and optional `IOAddressMap` availability after output linking.
