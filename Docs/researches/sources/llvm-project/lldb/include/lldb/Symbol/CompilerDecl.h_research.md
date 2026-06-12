# Research: sources/llvm-project/lldb/include/lldb/Symbol/CompilerDecl.h

## Purpose
Declares an opaque declaration handle that lets LLDB interact with compiler/type-system declarations without depending on a concrete frontend representation.

## Important APIs/Data Structures
`CompilerDecl` stores a `TypeSystem *` and opaque declaration pointer. It supports validity, ordering, equality, clear/set, type-system access, declaration name/mangled name, declaration context, type, function return/argument types, compiler context, and constant value extraction.

## Control Flow
Type-system plugins create `CompilerDecl` values around frontend declarations. Callers route queries back through the owning `TypeSystem`, which interprets the opaque pointer and returns LLDB types, names, contexts, or constants.

## Dependencies
Depends on `CompilerType`, `ConstString`, and LLDB private declarations.

## Integration Points
Integrated by expression evaluation, type lookup, declaration vendors, and symbol/type systems as the declaration-level counterpart to `CompilerType` and `CompilerDeclContext`.

## Risks
The opaque pointer is only meaningful to its `TypeSystem`; mixing handles across systems is invalid. Ordering is pointer-based and useful for containers, not semantic declaration ordering. Lifetime of the underlying frontend declaration must exceed handle use.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
