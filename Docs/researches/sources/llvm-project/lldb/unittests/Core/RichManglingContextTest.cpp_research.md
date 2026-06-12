# Research: sources/llvm-project/lldb/unittests/Core/RichManglingContextTest.cpp

## Purpose
This test verifies `RichManglingContext` parsing from Itanium mangled names and from already-demangled C++ method names.

## Important APIs/data structures
It uses `RichManglingContext`, `ConstString`, `CPlusPlusLanguage`, and parser methods `FromItaniumName`, `FromCxxMethodName`, `IsCtorOrDtor`, `ParseFunctionDeclContextName`, `ParseFunctionBaseName`, and `ParseFullName`.

## Control flow
The basic test parses `_ZN3foo3barEv` and checks context, basename, full name, and ctor/dtor state. The C++ method test compares Itanium-derived and demangled-name-derived contexts, including a random name and a global operator new name with empty context. The provider-switch test reuses one context object across Itanium and C++ providers. The allocation test demangles a short and very long Itanium name and checks that internal output storage reallocates or expands safely.

## Dependencies
The file depends on LLDB core mangling APIs, C++ language plugin initialization, utility strings, and GoogleTest.

## Integration points
It is part of `LLDBCoreTests` and protects richer function-name parsing used by symbol display and lookup.

## Risks
The long mangled-name test checks storage behavior indirectly through pointer inequality or length, not exact allocation strategy. Parsing expectations depend on C++ language plugin behavior.

## Test/build signals
Passing confirms both provider modes produce consistent parsed function parts and that long demangled names do not reuse insufficient storage.
