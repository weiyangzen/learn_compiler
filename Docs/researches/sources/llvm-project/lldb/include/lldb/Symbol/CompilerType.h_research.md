# Research: sources/llvm-project/lldb/include/lldb/Symbol/CompilerType.h

## Purpose
Declares LLDB opaque compiler-type wrapper and a broad forwarding API for querying and manipulating language-specific types.

## Important APIs/Data Structures
`CompilerType` stores a weak type-system pointer and opaque type pointer. It contains `TypeSystemSPWrapper` for checked shared ownership, validity/comparison operators, extensive type classification APIs, completion/definition checks, function/member/pointer/reference queries, record/base-class queries, display/type-name APIs, byte-size/layout/value conversion APIs, child/member enumeration, template argument queries, typedef/canonical type operations, and language/type-system accessors.

## Control Flow
Callers hold `CompilerType` as a language-neutral type handle. Each query locks or accesses the type system and dispatches to the concrete type-system plugin that understands the opaque type pointer. Results feed expression evaluation, value formatting, ABI decisions, and debug-info lookup.

## Dependencies
Depends on standard functional/optional/string/vector, `Scalar`, LLDB private declarations, LLVM `APSInt`, and LLVM casting support.

## Integration Points
This is one of the core symbol/type abstraction layers. It integrates Clang or other type systems with `ValueObject`, expression evaluation, ABI classification, variable display, and declaration lookup.

## Risks
The API surface is large, so new type-system implementations can accidentally leave behavior inconsistent. Weak type-system ownership means stale types can become invalid. Many calls have language-specific semantics; generic callers must handle unsupported or incomplete types defensively.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
