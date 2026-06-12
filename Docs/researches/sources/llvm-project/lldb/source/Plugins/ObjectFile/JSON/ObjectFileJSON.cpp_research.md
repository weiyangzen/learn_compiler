# Research: sources/llvm-project/lldb/source/Plugins/ObjectFile/JSON/ObjectFileJSON.cpp

## Purpose

`ObjectFileJSON.cpp` implements LLDB's JSON object-file plugin. It recognizes JSON object descriptions, parses architecture, UUID, type, sections, and symbols from JSON, creates LLDB sections and symbols from that data, and supports load-address assignment for the synthetic section list.

## Important APIs and Data Structures

- Plugin lifecycle: `ObjectFileJSON::Initialize()` and `Terminate()` register and unregister with `PluginManager`.
- Factories and discovery: `CreateInstance()`, `CreateMemoryInstance()`, `GetModuleSpecifications()`, and `MagicBytesMatch()`.
- Object behavior: `ParseHeader()`, `ParseSymtab()`, `CreateSections()`, and `SetLoadAddress()`.
- JSON mapping functions: `fromJSON(const json::Value &, ObjectFileJSON::Header &, json::Path)` and `fromJSON(const json::Value &, ObjectFileJSON::Body &, json::Path)`.
- Parsed state comes from `ObjectFileJSON::Header` (`triple`, `uuid`, optional `type`) and `ObjectFileJSON::Body` (`JSONSection` and `JSONSymbol` vectors).

## Control flow

`CreateInstance()` ensures a data extractor exists, checks that the selected data begins with `{`, maps the full file if the current buffer is partial, parses the full buffer with `llvm::json::parse`, maps the header, creates `ArchSpec` and `UUID`, defaults the object type to `eTypeDebugInfo`, maps the body, and constructs `ObjectFileJSON` with moved vectors of symbols and sections. `GetModuleSpecifications()` follows a lighter path: it verifies magic, ensures full data is present, parses only the header fields needed for `ModuleSpec`, and returns a one-entry `ModuleSpecList`.

`ParseHeader()` is trivial because creation already parsed the JSON header. `CreateSections()` lazily builds `m_sections_up`, creates top-level sections and one level of subsections from `JSONSection`, applies defaults for missing fields, sets permissions and section flags such as fake, encrypted, and thread-specific, and also appends top-level sections to the unified module section list. `ParseSymtab()` converts each `JSONSymbol` through `Symbol::FromJSON()` against the module section list and finalizes the symtab after adding all valid symbols. `SetLoadAddress()` computes either a direct slide or a slide from the lowest section file address, then installs load addresses for all parsed sections in the target.

## Dependencies

The implementation depends on `ObjectFileJSON.h`, LLDB `Module`, `ModuleSpec`, `PluginManager`, `Section`, `Symbol`, `Target`, logging utilities, and LLVM JSON support. It uses LLDB `JSONSection` and `JSONSymbol` conversion support through the section and symbol APIs, plus `ArchSpec`, `UUID`, `DataExtractor`, `FileSpec`, `ModuleSpecList`, `Symtab`, and `SectionList`.

## Integration points

The plugin is registered under the static name `JSON` and participates in LLDB's object-file plugin lookup. It feeds module-spec discovery, module section construction, symbol-table creation, and target section load-address mapping. Its JSON conversion functions are in `lldb_private`, making them available to LLVM JSON object mapping for the plugin's `Header` and `Body` structs.

## Risks

Magic detection only checks the first byte for `{`, so malformed JSON still reaches the parser and is rejected later through logged errors. The implementation converts the extractor's data to `StringRef` without using the explicit object slice length, so correctness depends on the extractor data representing the intended full JSON object. `CreateMemoryInstance()` is unsupported. Section ID allocation mixes explicit `user_id` values with an incrementing default ID counter, so duplicate explicit IDs or subsection IDs can create ambiguous section lookup. `SetLoadAddress()` returns success when sections have not yet been created, which matches lazy behavior but may hide ordering mistakes in callers.

## Test/Build Signals

Build signals include successful compilation with LLVM JSON support and link dependencies from the JSON plugin CMake target. Runtime signals include rejecting non-JSON inputs, logging parse and schema failures, producing module specs with the JSON triple and UUID, creating sections and subsections with correct addresses, sizes, permissions, and flags, converting JSON symbols into the `Symtab`, finalizing the symbol table, and applying load-address slides correctly for both offset and absolute-base modes.
