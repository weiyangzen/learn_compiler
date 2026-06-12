# Research: sources/llvm-project/lldb/include/lldb/Core/Mangled.h

## Purpose
`Mangled.h` defines `Mangled`, LLDB's compact representation of mangled and demangled symbol names. It lazily demangles, caches names in `ConstString`, identifies mangling schemes, supports language guessing, and stores optional rich demangled range metadata.

## Important APIs/Data Structures
Key enums are `NamePreference` and `ManglingScheme`. The object stores `m_mangled`, mutable `m_demangled`, and mutable `std::optional<DemangledNameInfo>`. APIs include `GetDemangledName`, `GetDisplayDemangledName`, `GetName`, `NameMatches`, `GuessLanguage`, `GetRichManglingInfo`, `GetManglingScheme`, `IsMangledName`, serialization `Encode`/`Decode`, `GetDemangledInfo`, and `GetBaseName`.

## Control Flow
Construction or `SetValue` auto-detects whether input is mangled. Demangling is deferred until an accessor requires it, then cached. Setting either name clears cached `DemangledNameInfo`. Batch rich-name users pass a reusable `RichManglingContext` and optional skip filter.

## Dependencies
The header depends on `DemangledNameInfo`, `ConstString`, LLDB language/types, regex/data encoder/extractor/string-table forward declarations, and LLVM `StringRef`.

## Integration Points
Symbols, functions, name indexes, breakpoint lookup, formatting, and language inference rely on this class. `RichManglingContext` handles provider-specific parsing.

## Risks
Lazy mutable caching means const access can allocate or demangle. `eManglingSchemeItanium` maps many languages to C++ for language guessing. Range metadata is invalidated on name mutation and may be absent for unsupported schemes.

## Test/Build Signals
Tests should cover scheme detection, lazy demangle caching, name preference fallback, regex matching, serialization, basename extraction, and rich info for Itanium and fallback demangled names.
