# Research: sources/llvm-project/lld/MachO/SyntheticSections.cpp

## Purpose
This file implements most linker-created Mach-O output sections. It writes the Mach-O header, dyld rebase/bind/lazy-bind/export/chained-fixup metadata, stubs and pointer sections, symbol/string tables, code signatures, cstring and literal merging, Objective-C metadata transformations, function-start/data-in-code tables, init offsets, and synthetic header symbols.

## Important APIs/Data Structures
Global `InStruct in` stores pointers to major synthetic sections, and `syntheticSections` records all `SyntheticSection` instances. `SyntheticSection` constructs a synthetic input section, applies section renaming, attaches itself as parent, and registers globally.

Important section classes implemented here include `MachHeaderSection`, `PageZeroSection`, `RebaseSection`, `GotSection`, `TlvPointerSection`, `BindingSection`, `WeakBindingSection`, `StubsSection`, `StubHelperSection`, `ObjCStubsSection`, `LazyPointerSection`, `LazyBindingSection`, `ExportSection`, `DataInCodeSection`, `FunctionStartsSection`, `SymtabSection`, `IndirectSymtabSection`, `StringTableSection`, `CodeSignatureSection`, `CStringSection`, `DeduplicatedCStringSection`, `WordLiteralSection`, `ObjCImageInfoSection`, `InitOffsetsSection`, `ObjCMethListSection`, and `ChainedFixupsSection`.

Supporting data structures include rebase state, bind opcode IR, binding maps, Objective-C selector-reference maps, STABS/symtab entries, string offset maps, literal maps, and chained-fixup segment/import records.

## Control Flow
Setup creates synthetic sections and symbols, then input scanning adds entries to GOT/TLV/stubs, binding maps, rebase locations, export candidates, cstring/literal inputs, Objective-C method-list inputs, and chained-fixup locations. `finalizeContents()` methods compute encoded byte streams and sizes once layout information is available but before final writing. `finalize()` methods handle cases that require strict address-order sequencing, such as stubs and Objective-C method-list sizing.

Writing is section-specific: headers emit Mach-O load command state; rebases and binds emit dyld opcode streams; stubs delegate machine-code bytes to `target`; symbol and indirect symbol tables serialize `nlist` and index records; code signatures write CodeDirectory/SuperBlob headers and later hashes; cstring/literal sections copy deduplicated or merged payloads; chained fixups emit starts-in-image, starts-in-segment, imports, and symbol strings.

## Dependencies
The file depends on `ConcatOutputSection`, `Config`, `ExportTrie`, `ICF`, `InputFiles`, `ObjC`, `OutputSegment`, `SectionPriorities`, `SymbolTable`, `Symbols`, lld context utilities, LLVM filesystem, LEB128, parallel support, `xxhash`, and SHA-256 support. It uses platform-specific CommonCrypto and `msync` on Apple hosts for code-signature behavior.

## Integration Points
`SymbolTable` supplies symbols and creates synthetic symbols referenced here. `OutputSegment` provides segment ordering, indexes, protections, and segment-relative offsets. `Target` supplies pointer sizes, relocation types, stub encoders, page size, header size, CPU metadata, and architecture-specific Objective-C stub encoders. `PriorityBuilder` orders cstrings. `InputFiles` supply object sections, symbols, data-in-code tables, call graph data, Objective-C image info, and local symbols.

## Risks
Many encodings are dyld ABI contracts. Segment indexes, offsets, bind ordinals, chained-fixup import formats, and code-signature sizes must match final layout exactly. `emitChainedFixups` changes both metadata emission and pointer-section contents. Cstring deduplication/tail merging must preserve required alignment and relocation offsets. Objective-C method-list rewriting shrinks structures and adjusts symbol sizes, so malformed inputs or missed selector refs can corrupt metadata. Code-signature hash logic depends on file offsets and host-specific cache invalidation behavior.

## Test/Build Signals
High-value tests include Mach-O header flags, rebase/bind/lazy-bind opcode streams, weak binding, chained fixups with addends and large ordinals, GOT/TLV/stub/lazy pointer contents, exports, function starts, data-in-code, symbol/string/indirect tables, ad-hoc code signatures, cstring deduplication and tail merging, word literal merging, Objective-C stubs and method-list relative encoding, Swift/ObjC image-info validation, init offsets, ICF STABS behavior, and both chained/non-chained fixup modes. Build signals include template instantiations for LP64/ILP32 symtabs and availability of SHA-256 backends.
