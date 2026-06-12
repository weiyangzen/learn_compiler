# Research: sources/llvm-project/flang/lib/Semantics/runtime-type-info.cpp

## Purpose

`runtime-type-info.cpp` builds compiler-created semantic symbols that describe Fortran derived types for the runtime. It synthesizes initialized static objects representing type descriptors, component descriptors, procedure pointer component descriptors, binding tables, special binding tables, type parameter values, array bounds, names, and default initialization data.

This file connects semantic derived-type information to runtime data structures defined by the builtin type-info module. It also collects non-type-bound defined I/O generic interfaces and decides when runtime type-info entries should be ignored in local scopes.

## Important APIs/Data Structures

- `RuntimeDerivedTypeTables BuildRuntimeDerivedTypeTables(SemanticsContext &)`: public entry point. It loads the type-info builtin module, walks global scopes, and fills descriptor symbols.
- `RuntimeTableBuilder`: internal builder that owns schema references, enum values, cached type-parameter ordering, ignored scopes, and the active diagnostic location.
- `RuntimeTableBuilder::DescribeTypes(Scope &, bool)`: recursively visits scopes, instantiates derived types outside derived-type scopes, and describes each derived type unless it belongs to schema/ignored scopes.
- `RuntimeTableBuilder::DescribeType(Scope &, bool)`: central routine that creates or reuses a `.dt.TYPE` descriptor, handles parameterized derived type instantiations, and fills descriptor fields.
- `DescribeComponent(...)`: overloaded for object components and procedure pointer components, producing `TYPE(Component)` or `TYPE(ProcPtrComponent)` constructors.
- `InitializeDataPointer(...)`: creates a wrapper derived type and initialized object so runtime data-pointer component initialization can be copied safely.
- `CollectBindings(const Scope &)`: collects inherited and local type-bound procedure bindings while respecting private non-deferred bindings.
- `CollectNonTbpDefinedIoGenericInterfaces(...)`: maps runtime type descriptors to non-type-bound defined I/O procedures visible in a scope.
- `ShouldIgnoreRuntimeTypeInfoNonTbpGenericInterfaces(...)`: determines whether type-scope non-TBP defined I/O entries should be suppressed for a local lookup.

Important data structures include `RuntimeDerivedTypeTables`, `Scope`, `Symbol`, `DerivedTypeSpec`, `DeclTypeSpec`, `ObjectEntityDetails`, `ProcEntityDetails`, `GenericDetails`, `ProcBindingDetails`, `evaluate::StructureConstructor`, `SomeExpr`, and runtime schema names such as `derivedtype`, `component`, `procptrcomponent`, `value`, `binding`, and `specialbinding`.

## Control Flow

The build flow is:

1. `BuildRuntimeDerivedTypeTables()` skips work when compiling `__fortran_builtins.f90` to avoid depending on the builtin module being generated.
2. It loads `typeInfoBuiltinModule` through `SemanticsContext::GetBuiltinModule()`.
3. `RuntimeTableBuilder` resolves schema derived types and enum constants from the builtin module.
4. `DescribeTypes(context.globalScope(), false)` recursively traverses scopes.
5. Each derived-type scope gets `DescribeType()`, unless it is schema-related or an uninstantiated kind-parameter PDT definition that should not be emitted yet.
6. `DescribeType()` creates the descriptor symbol before populating it, allowing recursive and mutually recursive type references.
7. It fills fields for name, size, type parameters, components, procedure pointer components, type-bound bindings, special procedures, parent presence, initialization/destruction/finalization/assignment shortcut flags, and runtime support tables.
8. Helper functions save constant arrays and strings as compiler-created `TARGET, SAVE` objects and reference them from descriptors.

Defined I/O support has a separate lookup flow:

1. `CollectNonTbpDefinedIoGenericInterfaces()` optionally imports visible host generic interfaces.
2. It scans non-derived scopes for generic defined I/O names.
3. It identifies each specific procedure's first derived-type `dtv` argument.
4. It maps the specific to the derived type's runtime descriptor unless the entry is already represented as a runtime special binding.
5. Local scopes override host entries for the same descriptor and defined-I/O kind.

## Dependencies

- Semantic model: `runtime-type-info.h`, `scope.h`, `symbol.h`, `tools.h`, `mod-file.h`.
- Evaluation layer: folding, designator folding, type and constant expression support, structure constructors, procedure designators, and characteristics.
- FIR naming: `flang/Optimizer/Support/InternalNames.h` supplies stable compiler-created name separators.
- Builtin module loading through `SemanticsContext::GetBuiltinModule()` and schema symbols from the type-info builtin module.
- Helper predicates from `tools.cpp`, such as `MayRequireFinalization()`, `MayHaveDefinedAssignment()`, component iterators, and defined I/O utilities.

## Integration Points

- The runtime descriptors are stored back into derived-type scopes with `set_runtimeDerivedTypeDescription()` and later consumed by lowering/runtime table generation.
- Compiler-created symbols are inserted into containing non-derived scopes and marked `CompilerCreated`; object/procedure symbols are also marked `ReadOnly`.
- The file depends on semantic offsets and sizes already being computed, because component descriptors record `symbol.offset()`, `symbol.size()`, shape bounds, and storage layout.
- Non-TBP defined I/O collection links generic interface visibility rules with runtime dispatch tables.
- The generated names are owned by `RuntimeDerivedTypeTables::names`, which keeps `SourceName` storage valid for lowering.

## Risks

- The schema contract is exact: missing fields or enum symbols in the builtin type-info module trigger `CHECK`s.
- Descriptor creation is recursive. The early creation of `.dt.TYPE` symbols is necessary; changing that order can break self-referential or mutually recursive types.
- Parameterized derived type handling distinguishes kind parameters from length parameters. Incorrect suffixing or parameter ordering can cause descriptor reuse for incompatible type instantiations.
- `InitializeDataPointer()` constructs synthetic derived types and inserts ignored scopes; mistakes here could make lowering dereference data-pointer initializers incorrectly or recursively describe synthetic helper types.
- Private binding override rules in `CollectBindings()` affect runtime dispatch. Incorrect handling can expose inaccessible bindings or drop valid overrides.
- Some nonconstant specification expressions still produce TODO diagnostics and fallback deferred values; this is a known semantic limitation.

## Test/Build Signals

- Build signal: changes in builtin type-info schemas, enum names, or FIR internal name separators should break `CHECK`s or compile-time references.
- Semantic/lowering signals include tests for derived type descriptors, default component initialization, finalization, defined assignment, type-bound procedures, procedure pointer components, parameterized derived types, inherited bindings, CUDA memory-space attributes, and defined I/O.
- Runtime behavior signals include correct intrinsic assignment, finalization/destruction short-circuiting, component initialization, and defined I/O dispatch for derived types.
