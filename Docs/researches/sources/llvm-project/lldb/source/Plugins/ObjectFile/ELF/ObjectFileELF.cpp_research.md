# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/ELF/ObjectFileELF.cpp

## Purpose

`ObjectFileELF.cpp` implements LLDB's ELF object-file plugin. It recognizes ELF files and in-memory ELF images, registers the plugin with `PluginManager`, builds `ModuleSpec` metadata, parses headers, sections, segments, notes, dynamic tables, symbols, relocations, and compressed data, and exposes those parsed results through the `ObjectFile` interface used by modules, targets, symbol tables, unwind code, and dynamic loaders.

## Important APIs and Data Structures

- Plugin entry points: `ObjectFileELF::Initialize()`, `Terminate()`, `CreateInstance()`, `CreateMemoryInstance()`, `GetModuleSpecifications()`, and `MagicBytesMatch()`.
- Core object APIs: `ParseHeader()`, `GetArchitecture()`, `GetUUID()`, `CreateSections()`, `ParseSymtab()`, `SetLoadAddress()`, `GetEntryPointAddress()`, `GetBaseAddress()`, `CalculateType()`, `CalculateStrata()`, `ReadSectionData()`, `ProgramHeaders()`, `GetSegmentData()`, `GetLoadableData()`, and `RelocateSection()`.
- ELF helpers: `ELFNote::Parse()`, anonymous `ELFRelocation`, `SegmentID()`, `VMAddressProvider`, `MergeSections()`, `FindMatchingSection()`, and architecture subtype helpers for MIPS, RISC-V, PPC64, and LoongArch.
- Cached state: `m_header`, `m_uuid`, `.gnu_debuglink` data, `m_program_headers`, `m_section_headers`, `m_dynamic_base_addr`, `m_dynamic_symbols`, `.gnu_debugdata` object file, dependent module list, entry point, `m_arch_spec`, and `m_address_class_map`.
- Dynamic and relocation APIs: `ParseDynamicSymbols()`, `FindDynamicSymbol()`, `PLTRelocationType()`, `ParseTrampolineSymbols()`, `ApplyRelocations()`, `RelocateDebugSections()`, `GetDynamicData()`, `GetDynstrData()`, `GetDynsymDataFromDynamic()`, `GetNumSymbolsFromDynamicHash()`, and `GetNumSymbolsFromDynamicGnuHash()`.

## Control flow

File-backed creation first ensures a data extractor exists, verifies ELF magic, maps the full file into writable storage when needed, sets the address byte size from the ELF identification bytes, constructs `ObjectFileELF`, and accepts it only if `GetArchitecture()` returns a valid architecture that can be applied to the module. Memory-backed creation validates magic, parses the header from the supplied memory buffer, reads enough process memory to include all program headers if necessary, then follows the same architecture validation path.

`GetModuleSpecifications()` parses the header and initializes a `ModuleSpec` with object offset/size, architecture, and OS ABI. It then expands the data slice if necessary, reparses extended headers, scans section headers for notes, build IDs, `.gnu_debuglink`, and architecture attributes, and falls back to CRC-derived UUIDs for files or note-segment CRCs for core files when no build ID exists.

Section creation first turns `PT_LOAD` and `PT_TLS` program headers into container sections, then parses section headers and places allocatable sections inside matching segments. `VMAddressProvider` rejects overlapping or zero-sized corrupt ranges, synthesizes addresses for relocatable objects whose section addresses are all zero, and keeps TLS ranges separate from normal load ranges. Created sections are merged into the module section list, and `.gnu_debugdata` can replace or add the symbol table from an embedded decompressed ELF.

Symbol parsing prefers `.symtab`, falls back to `.dynsym`, and can synthesize dynsym data from the dynamic table when section headers are insufficient. `ParseSymbols()` maps ELF symbol kinds and sections to LLDB symbol types, filters unhelpful local labels and selected Android oat symbols, handles ARM/AArch64/RISC-V mapping symbols, tracks alternate ISA address classes, preserves version suffixes, marks AArch64 thunks as trampolines, and stores symbols in the `Symtab`. PLT relocations synthesize trampoline symbols, unwind FDEs synthesize or size code symbols, and executable entry points get an artificial symbol if no real symbol covers them.

Dynamic parsing reads `PT_DYNAMIC` first and falls back to section headers. String and symbol table data are resolved either through sections or through `DT_STRTAB`, `DT_STRSZ`, `DT_SYMTAB`, `DT_SYMENT`, `DT_HASH`, and `DT_GNU_HASH` entries, with process-memory reads used for in-memory images. Debug-section relocation applies a limited set of relocations for ARM, i386, AArch64, LoongArch, and x86-64 relocatable objects.

## Dependencies

This implementation depends on LLDB core module, section, symbol, target, process, file-system, logging, progress, unwind, and utility classes. It depends heavily on `ELFHeader.h` structures (`ELFHeader`, `ELFProgramHeader`, `ELFSectionHeader`, `ELFSymbol`, `ELFDynamic`, `ELFRel`, `ELFRela`) and on LLVM ELF constants, binary-format dynamic tag definitions, CRC, decompression, LZMA, ARM and RISC-V attribute parsers, target parser features, interval maps, and string utilities.

## Integration points

The plugin is registered under the static name `elf` and is discovered through LLDB's object-file plugin manager. It feeds `ModuleSpecList` discovery, `Module` architecture selection, `SectionList` construction, `Symtab` population, target section load addresses, dynamic-loader rendezvous lookup through `DT_DEBUG` and MIPS debug-map tags, dependent module discovery through `DT_NEEDED`, breakpoint/address-class decisions for alternate ISA modes, unwind symbol synthesis from `.eh_frame`, and loadable segment extraction for target loading.

## Risks

ELF parsing is sensitive to truncated or corrupt files, extended header sentinel values, overlapping segment/section ranges, missing string tables, and object slices embedded in larger files such as Android zip-aligned shared libraries. UUID fallback based on CRC is weaker than build IDs and must stay slice-aware. Debug relocation mutates the writable mapped buffer and supports only selected architectures and relocation kinds. Alternate ISA classification depends on symbol and mapping-symbol interpretation, so regressions can affect breakpoint placement and disassembly. `.gnu_debugdata` depends on LZMA support and creates a second `ObjectFileELF` whose sections and symbols must be reconciled with the main object.

## Test/Build Signals

Build signals include successful compilation of the ELF plugin with LLVM Support, object decompression, target parser, and LLDB core/target/symbol utilities. Behavioral signals include recognizing disk and memory ELF files, parsing ELF32/ELF64 endianness correctly, producing valid module specs and UUIDs from GNU build IDs or CRC fallbacks, handling core files without section headers, creating sane segment/section trees, resolving `DT_NEEDED` dependencies and dynamic-loader debug addresses, reading compressed sections, parsing `.gnu_debugdata`, classifying ARM/Thumb/MIPS/RISC-V address classes, synthesizing PLT/unwind/entry symbols, and relocating debug sections in supported relocatable objects without warnings or crashes.
