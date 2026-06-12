# Research: sources/llvm-project/lldb/source/Symbol/CompilerType.cpp

## Purpose
`CompilerType.cpp` implements LLDB's language-neutral type handle. It forwards most type operations to a `TypeSystem` plugin while adding common helper logic for type classification, recursive base-class inspection, child lookup, scalar decoding, diagnostics, comparison, and lifetime-safe access to the type-system shared pointer.

## Important APIs/data structures
- `CompilerType` wraps a weak `TypeSystem` reference and an opaque compiler type handle.
- Classification APIs include aggregate, anonymous, array, vector, char, complete, const, function, pointer/reference, integer, enum, scalar, template, typedef, void, record, pointer-auth, and dynamic-type queries.
- Type transformation APIs include canonical/unqualified/typedefed types, array/pointer/reference/atomic/qualified variants, typedef creation, basic types, pointee/element types, and promoted integer types.
- Layout and member APIs include bit/byte size, alignment, encoding, format, child count, fields, direct/virtual bases, static fields, dereferenced type, child type by index/name, nested types, enumerators, and template arguments.
- Display/value APIs include type names, mangled/display names, descriptions, dumping, `GetValueAsScalar()`, `TypeDescription()`, and one-line formatter hints.
- `TypeSystemSPWrapper` wraps the locked shared pointer and supplies equality and `operator->`.

## Control flow
Most methods follow the same pattern: validate the opaque type, lock the weak type-system pointer with `GetTypeSystem()`, delegate to the plugin, and return a conservative default when invalid. Local helpers compose delegated calls, such as `IsPointerToScalarType()`, `IsRecordType()`, `IsContextuallyConvertibleToBool()`, and `CompareTypes()`. `IsVirtualBase()` recursively traverses virtual and direct base classes while carrying whether a virtual edge was seen. `GetNumberOfNonEmptyBaseClasses()` recursively counts direct bases with fields or non-empty bases. `GetByteSize()` converts successful bit-size results to bytes, preserving errors. `GetValueAsScalar()` rejects invalid, aggregate, complex, zero-sized, or unsupported encodings, then reads unsigned, signed, or IEEE data from a `DataExtractor` into `Scalar`.

## Dependencies
The file depends on `TypeSystem`, `Type`, `CompilerDecl`, `CompilerDeclContext`, `TypeMemberFunctionImpl`, `ValueObject`, `ExecutionContext`, `DataExtractor`, `Scalar`, `Stream`, `Debugger`, `LLDBLog`, LLVM `Expected`/errors, and LLDB type/language/format enums. Correct behavior depends heavily on concrete type-system implementations.

## Integration points
`CompilerType` is the primary symbol-layer type abstraction used by variables, expressions, formatters, function signatures, declaration vendors, data extractors, synthetic child providers, and language runtimes. It lets LLDB share high-level type logic while delegating AST-specific details to Clang or other type systems.

## Risks
Many methods silently return defaults for invalid types, which can collapse distinct failure modes into false, zero, empty, or invalid values. Some operations lock a weak type-system pointer; expired type systems make otherwise non-null opaque types unusable. `CompareTypes()` falls back to fully unqualified type-name equality, which is weaker than semantic equivalence and can collide across scopes. Recursive base traversal can be expensive or problematic on unusual type graphs. `GetStaticFieldWithName()` assumes `GetTypeSystem()` is usable after `IsValid()`. Floating-point scalar extraction uses host type sizes and reinterpret casts, so portability depends on platform assumptions.

## Test/build signals
Build signals come from broad `TypeSystem` virtual API coverage. Tests should exercise invalid wrappers, expired type systems, scalar decoding for signed/unsigned/floating encodings, byte-size error propagation, pointer/reference/array helpers, enum signedness, virtual-base discovery, child lookup paths, template arguments, typedef/canonical names, pointer-auth qualifiers, formatter type selection, and equality across same and different type systems.
