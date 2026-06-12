# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/JSON/ObjectFileJSON.h

## Purpose

`ObjectFileJSON.h` declares LLDB's JSON object-file reader plugin. It defines the plugin factory surface, `ObjectFile` overrides, parsed JSON header/body structures, cached architecture/UUID/type/section/symbol state, and JSON mapping hooks used by `ObjectFileJSON.cpp`.

## Important APIs and Data Structures

- Public plugin APIs: `Initialize()`, `Terminate()`, `GetPluginNameStatic()`, `GetPluginDescriptionStatic()`, `CreateInstance()`, `CreateMemoryInstance()`, `GetModuleSpecifications()`, and `MagicBytesMatch()`.
- `ObjectFile` overrides: `ParseHeader()`, `GetByteOrder()`, `IsExecutable()`, `GetAddressByteSize()`, `GetAddressClass()`, `ParseSymtab()`, `IsStripped()`, `CreateSections()`, `Dump()`, `GetArchitecture()`, `GetUUID()`, `GetDependentModules()`, `CalculateType()`, `CalculateStrata()`, and `SetLoadAddress()`.
- `Header` stores `triple`, `uuid`, and optional `ObjectFile::Type`.
- `Body` stores `std::vector<JSONSection>` and `std::vector<JSONSymbol>`.
- Cached members include `m_arch`, `m_uuid`, `m_type`, optional `m_size`, `m_symbols`, and `m_sections`.
- Free `fromJSON()` declarations provide LLVM JSON object mapping for `Header` and `Body`.

## Control flow

The header models JSON object files as already-parsed metadata rather than as binary data requiring incremental header reads. Factory methods parse JSON into `Header` and `Body`, the constructor stores the resulting architecture, UUID, type, symbols, and sections, and the public overrides simply expose that cached state or materialize LLDB sections and symbols from it. Byte order and address size are delegated to `m_arch`, while JSON object files are always non-executable, user-strata, and not stripped.

## Dependencies

The header depends on LLDB `ObjectFile`, `ArchSpec`, and JSON-capable LLDB section/symbol structures exposed through the `ObjectFile` and symbol interfaces. It also depends on LLVM JSON support and standard optional/vector/string storage.

## Integration points

`ObjectFileJSON` integrates with LLDB through the standard object-file plugin manager and `ObjectFile` virtual interface. It provides module-spec discovery from JSON header fields, creates LLDB sections from `JSONSection`, creates symbols from `JSONSymbol`, and lets targets assign load addresses to the generated section list. The `fromJSON()` overloads integrate directly with `llvm::json::ObjectMapper`.

## Risks

The plugin trusts JSON schema conversion to validate required fields. Missing or invalid architecture triples and UUID strings can produce weak module specs even when JSON syntax is valid. `m_size` is declared but not populated in the current implementation, which could mislead future changes if assumed meaningful. `CreateMemoryInstance()` is declared but implemented as unsupported. `GetAddressClass()` always returns invalid, so JSON object files cannot currently supply code/data classification through this interface.

## Test/Build Signals

Build signals include compatibility with the current `ObjectFile` virtual method set, `JSONSection` and `JSONSymbol` definitions, and LLVM JSON mapping APIs. Behavioral signals include plugin registration under `JSON`, successful module-spec extraction, correct cached byte order/address size through `ArchSpec`, section creation from nested JSON data, symbol-table conversion via `Symbol::FromJSON()`, and stable load-address behavior after sections are materialized.
