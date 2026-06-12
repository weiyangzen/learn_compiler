# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/ELF/ObjectFileELF.h

## Purpose

`ObjectFileELF.h` declares LLDB's generic ELF object-file reader plugin and the helper state it needs to implement the `ObjectFile` protocol. It defines the public plugin factory surface, ELF-specific metadata accessors, section/symbol/dynamic parsing helpers, debug relocation support, and cached parsed data used by `ObjectFileELF.cpp`.

## Important APIs and Data Structures

- `ELFNote` stores note header fields and note owner text, with `Parse()` and `GetByteSize()` helpers for aligned ELF note traversal.
- `ObjectFileELF` public APIs include plugin registration, file and memory factories, module-spec discovery, magic matching, `ParseHeader()`, `SetLoadAddress()`, byte-order/address-size accessors, executable/type/strata queries, address-class lookup, symtab parsing, section creation, dumping, architecture and UUID lookup, debug-link lookup, dependency discovery, image-info lookup, entry/base address lookup, section-data reads, program-header access, segment-data extraction, linker annotation stripping, and debug-section relocation.
- Private collections include `ProgramHeaderColl`, `SectionHeaderColl`, `DynamicSymbolColl`, and `FileAddressToAddressClassMap`.
- `ELFSectionHeaderInfo` extends `ELFSectionHeader` with a cached `ConstString` name. `ELFDynamicWithName` pairs a dynamic table entry with its resolved string name.
- Cached members cover header, UUID, `.gnu_debuglink`, program and section headers, dynamic base/symbols, embedded `.gnu_debugdata`, dependent modules, entry point, architecture, and address-class map.

## Control flow

The header separates public `ObjectFile` overrides from private parsing stages. Public calls such as `GetArchitecture()`, `GetUUID()`, `CreateSections()`, `ParseSymtab()`, and `GetDependentModules()` trigger lazy private parsers for program headers, section headers, dynamic entries, symbols, notes, and dependencies. File and memory factories construct instances only after magic and architecture validation.

Section and symbol control flow is structured around cached parse-once collections. Section headers and program headers are read into vectors, section IDs are derived from section-header indexes, segment IDs are synthetic bitwise-complemented program-header indexes, and symbol parsing updates both the LLDB `Symtab` and the address-class map used for alternate ISA lookup. Dynamic-data helpers abstract whether dynamic entries point into file sections or live process memory.

## Dependencies

The header depends on `lldb/Symbol/ObjectFile.h`, `ArchSpec`, `FileSpec`, `UUID`, LLDB private types, and local `ELFHeader.h`. It also uses C++ standard containers and optionals. Implementation-side declarations imply dependencies on `Target`, `Section`, `Symtab`, `DataExtractor`, `DWARFCallFrameInfo`, `ELFProgramHeader`, `ELFSectionHeader`, `ELFDynamic`, and writable data buffers.

## Integration points

`ObjectFileELF` is consumed through LLDB's object-file plugin interface and therefore integrates with module loading, target load-address assignment, section lists, symbol tables, unwind tables, dynamic loader rendezvous discovery, dependency scanning, debug-info relocation, and object loading. `GetDebugLink()` exposes `.gnu_debuglink` metadata for separate debug-file lookup, while `GetLoadableData()` supports target loaders that need segment bytes and destination addresses.

## Risks

The class owns many lazy caches, so ordering assumptions matter: architecture and UUID queries can force note/section parsing, and symtab parsing can delegate to an embedded `.gnu_debugdata` object. Section IDs rely on ELF section indexes while segment IDs use synthetic negative IDs, so collisions or misuse would affect address resolution. The dynamic helpers must correctly interpret `d_ptr` as either file address or load address depending on whether the object is file-backed or memory-backed. Debug relocation assumes writable file data created by the factory.

## Test/Build Signals

Build signals include this header compiling against the current `ObjectFile` virtual interface and `ELFHeader.h` type definitions. Test signals include successful plugin registration, valid factory creation for ELF32/ELF64 files and memory images, stable lazy parsing across repeated calls, correct section and symbol IDs, alternate ISA address classification, `.gnu_debuglink` and `.gnu_debugdata` behavior, dependent-module discovery, dynamic-table fallback parsing, and debug relocation on supported relocatable files.
