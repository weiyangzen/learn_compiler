# Research: sources/llvm-project/lldb/source/Core/Mangled.cpp

## Purpose
`Mangled.cpp` implements LLDB's `Mangled` value object: a compact representation of a symbol name that may have a mangled spelling, a demangled spelling, or both. It classifies mangling schemes, lazily demangles names, caches relationships through `ConstString` counterparts, exposes display and lookup-oriented name preferences, supports regex matching and language guessing, and serializes/deserializes names for `DataFileCache`-style storage.

The file is explicitly performance-sensitive. It avoids demangling until needed, records failed demangle attempts with an empty `ConstString`, and uses counterpart links so repeated `Mangled` objects can reuse string-pool demangling results.

## Important APIs/Data Structures
- `Mangled::GetManglingScheme` recognizes MSVC (`?`), Rust v0 (`_R`), D (`_D` plus length or `_Dmain`), Itanium (`_Z` and `___Z`), and Swift (`_Tt*`, `$S`, `$s`, `$e`, `_$*`, `@__swiftmacro_`) prefixes.
- `Mangled::SetValue` chooses whether an input name is stored as `m_mangled` or `m_demangled`, clearing cached demangled info each time.
- `GetMSVCDemangledStr`, `GetItaniumDemangledStr`, `GetRustV0DemangledStr`, and `GetDLangDemangledStr` wrap LLVM demanglers and emit demangle logs.
- `Mangled::GetRichManglingInfo` fills a `RichManglingContext` for Itanium names directly and for MSVC names by first demangling and then parsing as a C++ method name.
- `Mangled::GetDemangledNameImpl` is the lazy demangling core and optionally forces Itanium `DemangledNameInfo` extraction.
- `MangledEncoding` defines serialized forms: `Empty`, `DemangledOnly`, `MangledOnly`, and `MangledAndDemangled`.
- `Mangled::GetBaseName` slices the computed demangled string using `DemangledNameInfo::BasenameRange`.

## Control Flow
Construction from `ConstString` or `StringRef` funnels into `SetValue`, which classifies the name using `GetManglingScheme`. Most consumers call `GetName`, `GetDemangledName`, `NameMatches`, or stream dumping; those paths call `GetDemangledNameImpl` only when a demangled string is required.

`GetDemangledNameImpl` first returns an existing demangled-only value, then tries `ConstString::GetMangledCounterpart`, then invokes the demangler selected by `GetManglingScheme`. Successful demangling stores a counterpart relationship and frees the demangler buffer. Failure stores an empty string so subsequent non-forced calls know the attempt already failed.

`GetRichManglingInfo` has a separate scheduled/batch demangling path. It asserts a mangled name is present, applies an optional skip callback, uses `RichManglingContext::FromItaniumName` for Itanium, and uses the normal MSVC demangler plus `RichManglingContext::FromCxxMethodName` for MSVC. Rust, D, and Swift do not provide rich context here.

Encoding computes the minimal persisted representation based on which strings are present and whether the demangled string is a known counterpart of the mangled string. Decoding restores the stored `ConstString` values and resets rich demangled info.

## Dependencies
This file depends on LLDB core and utility types including `DataFileCache`, `DemangledNameInfo`, `RichManglingContext`, `Language`, `ConstString`, `DataEncoder`, `RegularExpression`, `Stream`, `LLDBLog`, and `Log`. It uses LLVM demangling APIs from `llvm/Demangle/Demangle.h`, `ItaniumPartialDemangler`, string helpers, and `llvm::StringRef`.

Runtime behavior also depends on language plugins through `Language::FindPlugin` and `Language::ForEach`, which supply display demangling, argument stripping, and language guessing.

## Integration Points
`Module.cpp` uses `Mangled` while pruning function lookup results and demangling possibly-mangled symbol names. Symbol tables and symbol contexts consume `Mangled::NamePreference` to choose mangled, demangled, or demangled-without-arguments forms. `RichManglingContext.cpp` provides the richer parser used by `GetRichManglingInfo`. `DataFileCache` integration is through `Encode`, `Decode`, `ConstStringTable`, and `StringTableReader`.

The demangling log category `LLDBLog::Demangle` is a diagnostic integration point. Language plugin integration determines display names, basename handling outside Itanium metadata, and whether a symbol name appears to belong to a language.

## Risks
- Prefix-based scheme detection can produce false positives for ordinary names that resemble mangled spellings, although Swift old-style checks intentionally narrow some cases.
- `GetDemangledNameImpl(force=true)` can redo work and overwrites `m_demangled_info`; callers must understand the lazy cache semantics.
- Swift demangling is intentionally unsupported here, so Swift mangled names can be recognized but not demangled in llvm.org builds.
- Empty string is used as a failed-demangle sentinel, so code must distinguish null from empty `ConstString`.
- Itanium basename extraction assumes `DemangledNameInfo` ranges align with the current demangled string.
- Manual memory ownership from LLVM demanglers requires every successful path to free returned buffers.

## Test/Build Signals
Compilation validates availability of LLVM demangler APIs, LLDB `ConstString` counterpart methods, and serialization helpers. Runtime test signals should cover scheme classification, lazy demangle cache reuse, failed demangle sentinel behavior, Itanium basename extraction, encode/decode round trips for all `MangledEncoding` values, regex matching against both spellings, and language-plugin display/argument-stripping behavior. Demangle logging can also expose failures or unexpected scheme selection during LLDB symbol lookup tests.
