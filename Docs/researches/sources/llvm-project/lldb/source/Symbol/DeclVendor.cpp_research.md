# Research: sources/llvm-project/lldb/source/Symbol/DeclVendor.cpp

## Purpose
`DeclVendor.cpp` provides the default `DeclVendor::FindTypes()` helper, converting declaration lookup results into compiler types. It gives declaration vendors a shared implementation for type lookup by name.

## Important APIs/data structures
- `DeclVendor::FindTypes(ConstString name, uint32_t max_matches)` returns a vector of `CompilerType`.
- It calls the virtual `FindDecls()` implementation supplied by a concrete declaration vendor.
- It consumes `CompilerDecl` handles and asks their `TypeSystem` for `GetTypeForDecl()`.

## Control flow
The method initializes empty declaration and type vectors, invokes `FindDecls()` with append enabled and the requested match cap, then iterates over returned declarations. Each declaration is converted through its owning type system, and non-empty types are appended to the result.

## Dependencies
The file depends on `DeclVendor`, `CompilerDecl`, `CompilerType`, `TypeSystem`, and `ConstString`. Actual lookup behavior is supplied by subclasses.

## Integration points
Declaration vendors provide external or language-specific declarations to LLDB expression parsing and type lookup. This helper is the bridge from name-based declaration search to `CompilerType` values that the rest of the symbol and expression systems can use.

## Risks
The code assumes returned `CompilerDecl` objects have valid type systems. `max_matches` is only as effective as the concrete `FindDecls()` implementation. Declarations that are not types or cannot be converted are silently skipped, which is useful for mixed lookup results but can hide incomplete vendor implementations.

## Test/build signals
Tests should use a fake or concrete `DeclVendor` that returns multiple declarations, non-type declarations, and no matches, verifying result filtering and match limits. Build coverage should ensure `FindDecls()` and `TypeSystem::GetTypeForDecl()` signatures remain aligned.
