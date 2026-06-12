# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/Mach-O/ObjectFileMachO.h

## Purpose
`ObjectFileMachO.h` declares LLDB's Mach-O object-file plugin interface for 32-bit and 64-bit Mach-O files, including normal object parsing, in-memory image support, core-file support, shared-cache handling, and Mach-O core metadata extraction. The file is a header-only view of the plugin contract; implementation lives elsewhere, but this header defines the behavioral surface LLDB expects from the Mach-O reader.

## Important APIs and Data Structures
The central type is `ObjectFileMachO`, an `lldb_private::ObjectFile` subclass with plugin registration APIs (`Initialize`, `Terminate`, `CreateInstance`, `CreateMemoryInstance`, `GetModuleSpecifications`, `SaveCore`, `MagicBytesMatch`). It overrides object-file protocol methods for header parsing, section creation, symbol parsing, UUID/architecture extraction, base and entry addresses, addressable bits, version reporting, load address setup, core-file thread contexts, process metadata, and image loading.

Important private/protected data structures include `MachOCorefileImageEntry`, `LCNoteEntry`, and `MachOCorefileAllImageInfos` for Mach-O core notes; `SymtabCommandLargeOffsets`, `DyldInfoCommandLargeOffsets`, `DysymtabCommandLargeOffsets`, and `LinkeditDataCommandLargeOffsets` for representing load-command offsets that may need wider-than-32-bit arithmetic in memory images; and cached fields such as `m_header`, `m_dysymtab`, `m_mach_sections`, version tuples, entry point, thread-context offsets, re-exported dylibs, and shared-cache/linkedit bookkeeping.

## Control flow
Creation flows through static factory methods, then `ParseHeader`, section creation, symbol parsing, and metadata queries are called lazily by LLDB. For core files, callers can query main-binary metadata, thread extra information, process metadata, loaded images, and per-thread register contexts. Several helper methods imply a load-command traversal pipeline: parse the header, enumerate load commands, process segment and dysymtab commands, sanitize segment commands, calculate section load addresses for memory images, and then build sections/symbols.

## Dependencies
This header depends on LLDB core object abstractions (`ObjectFile`, `Address`, `SaveCoreOptions`, `FileSpecList`, `RangeMap`, `StreamString`, `UUID`) and LLVM Mach-O declarations via `lldb/Host/SafeMachO.h`. It also uses `std::optional` for optional version values and LLDB's `StructuredData`/register/thread types through inherited method signatures.

## Integration points
The plugin integrates with LLDB's object-file plugin manager through the static registration and factory methods. It feeds module discovery via `GetModuleSpecifications`, symbol discovery via `ParseSymtab`, target loading via `SetLoadAddress`, dynamic-loader/shared-cache behavior via the shared-cache UUID helpers, and core-file workflows via `SaveCore`, `LoadCoreFileImages`, and thread context APIs.

## Risks
Mach-O load commands contain many 32-bit offsets that can become virtual-memory-relative offsets larger than 4 GiB; the large-offset mirror structures exist to reduce truncation risk. Core-file support depends on LC_NOTE payload interpretation and can fail or misidentify images if notes are malformed. Shared-cache optimization has correctness risk if the process shared-cache UUID and LLDB host cache UUID are confused. Lazy parsing and cached state require callers to hold module mutexes consistently in the implementation.

## Test/Build Signals
Build signals are the plugin registration signatures and override coverage: changes here should compile against `ObjectFile`'s virtual interface and all Mach-O implementation definitions. Useful test signals include loading Mach-O executables, dylibs, kexts, shared-cache images, stripped binaries, core files with LC_NOTE metadata, and memory-backed Mach-O images, plus verifying UUID, architecture, sections, symbol table, entry point, versions, and core thread contexts.
