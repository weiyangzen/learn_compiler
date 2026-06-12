# Research: sources/llvm-project/flang/include/flang/Semantics/runtime-type-info.h

## Purpose
Declares the semantic interface that builds runtime derived-type description tables and discovers defined I/O/binding metadata needed by descriptors and lowering.

## Important APIs/Data Structures
`RuntimeDerivedTypeTables` holds the schema scope and generated object names. Constants identify the builtin module/type/component names: `__fortran_type_info`, `derivedtype`, `binding`, and `proc`. APIs include `BuildRuntimeDerivedTypeTables`, `CollectBindings`, `CollectNonTbpDefinedIoGenericInterfaces`, and overloads of `ShouldIgnoreRuntimeTypeInfoNonTbpGenericInterfaces`.

## Control Flow
The header declares collection/build routines. The intended flow is to inspect semantic scopes for derived types and generic interfaces, collect bindings/non-type-bound defined I/O entries, and produce compiler-created static initializers.

## Dependencies
Depends on `common::Reference`, `Symbol`, `Scope`, `DerivedTypeSpec`, `DeclTypeSpec`, standard maps/sets/vectors, and raw streams.

## Integration Points
Integrated with semantic finalization and runtime descriptor generation. Lowering and runtime type info consumers rely on the produced symbols and names matching the builtin Fortran module contract.

## Risks
String constants must stay synchronized with the builtin module implementation. Defined I/O filtering is subtle because module files, runtime entries, and non-type-bound generics can duplicate or shadow one another.

## Test/Build Signals
Tests should cover derived type descriptors, type-bound bindings, non-type-bound defined I/O, parameterized derived types, and module-file round trips. Build signals come from Semantics and lowering files using these declarations.
