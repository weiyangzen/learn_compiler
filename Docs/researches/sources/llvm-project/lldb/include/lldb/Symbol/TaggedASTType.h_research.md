# Research: sources/llvm-project/lldb/include/lldb/Symbol/TaggedASTType.h

## Purpose
`TaggedASTType.h` declares `TaggedASTType`, a lightweight pair of AST type pointer and tag metadata.

## Important APIs and Data Structures
The header defines `lldb_private::TaggedASTType`, with a `lldb::opaque_compiler_type_t type` and a `CompilerType::Payload tag`. It provides a default constructor and a constructor from both fields.

## Control Flow
There is no behavior beyond construction. Code that needs to associate language/type-system-specific payload data with an opaque compiler type can pass this struct around.

## Dependencies
The file depends on `CompilerType` and LLDB private declarations.

## Integration Points
`TaggedASTType` integrates with the `CompilerType`/`TypeSystem` layer, especially where opaque AST nodes need side-band payloads such as language-specific flags or pointer-auth/type metadata.

## Risks
The `type` field is an opaque pointer whose validity depends on the owning `TypeSystem`. Passing it to the wrong type system is unsafe. The tag has no validation in this struct, so producer and consumer must agree on its meaning.

## Test/Build Signals
Build signals are constructor and payload type compatibility. Tests should focus on consumers that convert `TaggedASTType` into `CompilerType` or language-specific type metadata and ensure type-system ownership is preserved.
