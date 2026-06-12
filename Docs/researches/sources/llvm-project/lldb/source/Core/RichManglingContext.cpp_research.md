# Research: sources/llvm-project/lldb/source/Core/RichManglingContext.cpp

## Purpose
`RichManglingContext.cpp` implements a reusable parser context for extracting structured information from demangled function names. It supports two providers: LLVM's `ItaniumPartialDemangler` for Itanium mangled names and LLDB's C++ language plugin method-name parser for already-demangled C++ method names.

The class avoids repeated allocations by keeping an Itanium output buffer and hides provider differences behind methods for full name, function basename, declaration context, and constructor/destructor classification.

## Important APIs/Data Structures
- `RichManglingContext::~RichManglingContext` frees the Itanium buffer and resets the C++ method parser.
- `ResetCxxMethodParser` clears the language-plugin parser and asserts it is only used for the C++ provider.
- `ResetProvider` resets provider-specific state and sets the active `InfoProvider`.
- `FromItaniumName(ConstString mangled)` initializes `m_ipd` by partial demangling, switches provider on success, and optionally logs the full demangled name.
- `FromCxxMethodName(ConstString demangled)` finds the C++ language plugin, creates a method-name parser, and switches provider.
- `IsCtorOrDtor`, `ParseFunctionBaseName`, `ParseFunctionDeclContextName`, and `ParseFullName` dispatch to the active provider.
- `processIPDStrResult` normalizes `ItaniumPartialDemangler` string results, updates `m_ipd_buf` and `m_ipd_buf_size` after reallocations, and returns an `llvm::StringRef` without the null terminator.

## Control Flow
Clients first initialize the context with `FromItaniumName` or `FromCxxMethodName`. Initialization resets any previous C++ parser and records the active provider. Query methods assert a provider is active, switch over provider kind, and call either `ItaniumPartialDemangler` extraction methods using the reusable buffer or the C++ method parser's accessors.

When Itanium extraction returns a buffer, `processIPDStrResult` handles null failure by clearing the buffer and returning an empty reference. On success it validates null termination, updates the stored buffer pointer and size if the demangler reallocated, logs reallocations, and returns the string excluding the terminator.

## Dependencies
The file depends on `RichManglingContext.h`, LLDB demangle logging, `Language::FindPlugin`, C++ `Language::MethodName` behavior, `ConstString`, LLVM `StringRef`, and LLVM's Itanium partial demangler through the class definition in the header.

## Integration Points
`Mangled.cpp` uses `RichManglingContext` in `Mangled::GetRichManglingInfo`, feeding Itanium mangled names directly or MSVC names after regular demangling. Language plugins integrate through `Language::FindPlugin(eLanguageTypeC_plus_plus)` and provide method-name parsing for demangled MSVC names. Demangle logging integrates with `LLDBLog::Demangle`.

## Risks
- Query methods assert initialization; calling them before a successful `From*` call is invalid.
- The C++ method parser path only detects destructors by basename starting with `~`, so constructor detection is unavailable there.
- `FromCxxMethodName` returns true after constructing the parser without checking parser validity in this file.
- `processIPDStrResult` returns references into `m_ipd_buf`; callers must consume them before another parse operation may overwrite the buffer.
- Buffer ownership relies on `ItaniumPartialDemangler` allocation/reallocation conventions and `std::free` in the destructor.
- Provider reset only explicitly clears the C++ parser; Itanium parser state is overwritten by subsequent `partialDemangle` calls.

## Test/Build Signals
Build signals validate access to language plugins, method-name parser APIs, and Itanium partial demangler methods. Tests should cover successful and failed Itanium initialization, full/base/context extraction, buffer reallocation behavior, constructor/destructor detection for Itanium, C++ demangled-method parsing, destructor detection in the C++ provider, repeated provider switching, and empty results from failed IPD queries.
