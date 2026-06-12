# Research: sources/llvm-project/lld/MachO/Writer.cpp

## Purpose
Implements the Mach-O final writer: load-command construction, symbol/relocation scanning, output-section creation, segment/address assignment, `__LINKEDIT` finalization, file writing, optimization hints, chained-fixup linking, UUID generation, and code signing hashes.

## Important APIs/Data Structures
The private `Writer` class orchestrates the link. Nested `LoadCommand` subclasses serialize Mach-O commands such as segments, dyld info, symtab/dysymtab, dylib loads, rpaths, version/build info, UUID, code signature, exports trie, and chained fixups. Public entry points are `writeResult<LP64/ILP32>`, `resetWriter`, and `createSyntheticSections`.

## Control Flow
`run` treats special undefineds, scans symbols, prepares Objective-C helpers, scans relocations, reports errors, creates output sections, sorts sections, creates load commands, assigns addresses, writes the map concurrently, finalizes `__LINKEDIT`, and commits the output file. Relocation scanning populates GOT/stubs/rebase/bind/chained-fixup structures, while symbol scanning feeds unwind info and dylib reference state.

## Dependencies
Depends on Mach-O config, input files/sections, optimization hints, map files, output sections/segments, priorities, symbol table, synthetic sections, target info, unwind info, LLD arrays/context helpers, LLVM Mach-O constants, parallel utilities, path support, time profiling, threads, and xxhash.

## Integration Points
This is the convergence point for the Mach-O backend. It consumes parser/config state, input-section state, synthetic sections, target hooks, map-file generation, and output buffering.

## Risks
Ordering is critical: synthetic sections must be created before scans, `__LINKEDIT` contents depend on finalized non-linkedit addresses, and load commands must match final section/segment offsets. Parallel writes require sections to target disjoint byte ranges. Chained fixup chains must be sorted and page-local.

## Test/Build Signals
Mach-O lit tests that inspect load commands, segments, binding, stubs, weak symbols, Objective-C metadata, chained fixups, UUIDs, code signatures, and map files provide broad coverage; build signals include successful LP64 and ILP32 template instantiation.
