# Research: sources/llvm-project/lldb/include/lldb/Core/RichManglingContext.h

## Purpose
`RichManglingContext.h` defines a reusable context for extracting structured information from mangled or demangled function names. It provides a uniform wrapper over LLVM's Itanium partial demangler and LLDB language-plugin method-name parsing.

## Important APIs/Data Structures
`RichManglingContext` stores an active provider enum, `llvm::ItaniumPartialDemangler`, malloc/realloc-managed demangler buffer, buffer size, and optional `Language::MethodName` parser. Public APIs include `FromItaniumName`, `FromCxxMethodName`, `IsCtorOrDtor`, `ParseFunctionBaseName`, `ParseFunctionDeclContextName`, and `ParseFullName`.

## Control Flow
Callers reset the context from either a mangled Itanium name or an already-demangled C++ method name. Subsequent parse calls dispatch to the selected provider. Provider reset helpers clean up stale parser state and maintain the buffer ownership rules required by LLVM's partial demangler.

## Dependencies
The header depends on LLDB language support, `ConstString`, LLVM `Any`, `SmallString`, and `Demangle.h`.

## Integration Points
`Mangled::GetRichManglingInfo` uses this object for efficient batch name-index population. Function lookup, basename extraction, and constructor/destructor detection can consume its parsed fragments.

## Risks
The demangler buffer is a raw malloc-managed pointer because LLVM may resize it with `realloc`; using new/delete would be incorrect. Callers must initialize the context with one of the `From*` methods before parsing.

## Test/Build Signals
Tests should cover Itanium names, fallback C++ demangled method names, constructor/destructor detection, base-name and declaration-context extraction, repeated reuse of one context, and provider reset memory safety.
