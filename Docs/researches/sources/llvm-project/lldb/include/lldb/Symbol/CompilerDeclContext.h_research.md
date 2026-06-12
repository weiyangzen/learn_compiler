# Research: sources/llvm-project/lldb/include/lldb/Symbol/CompilerDeclContext.h

## Purpose
Declares an opaque compiler declaration-context handle for namespace/class/function scope lookup.

## Important APIs/Data Structures
`CompilerDeclContext` stores a `TypeSystem *` and opaque context pointer. It supports validity, ordering, compiler-context retrieval, name lookup via `FindDeclByName`, class-method checks, language lookup, containment checks, type-system/context access, clear/set, context name, and scope-qualified name.

## Control Flow
Type-system plugins return declaration contexts for scopes. LLDB lookup code asks the context to find declarations by name or determine containment/language; the concrete frontend performs the actual semantic lookup.

## Dependencies
Depends on `Type.h`, `ConstString`, LLDB private declarations, and vector storage.

## Integration Points
Integrated by expression parser lookup, type-system scopes, `CompilerDecl`, and block/function declaration context queries.

## Risks
Like `CompilerDecl`, the opaque pointer is type-system-specific. `IsContainedInLookup` can affect name resolution and expression parsing correctness. Empty contexts must be handled distinctly from valid global contexts.

## Test/Build Signals
Build signals come from LLDB symbol/unwind modules compiling against these declarations. Runtime signals include symbol lookup, source lookup, stack unwinding, variable resolution, line table queries, and debug-info parser tests.
