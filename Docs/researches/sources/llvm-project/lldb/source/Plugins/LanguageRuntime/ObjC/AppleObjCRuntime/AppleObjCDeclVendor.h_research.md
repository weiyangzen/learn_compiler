# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCDeclVendor.h

## Purpose
Declares `AppleObjCDeclVendor`, the LLDB `DeclVendor` implementation that creates Objective-C declarations from Apple runtime metadata.

## Important APIs and Data Structures
`AppleObjCDeclVendor` derives from `DeclVendor`, provides `FindDecls`, and declares private `GetDeclForISA` and `FinishDecl`. It stores an `ObjCLanguageRuntime` reference, a `TypeSystemClang`, an encoding-to-type realizer, an external AST source pointer, and `m_isa_to_interface`, a dense map from Objective-C ISA values to Clang interface declarations.

## Control flow
Consumers call `FindDecls` with a class name. The vendor maps names to ISA values through the runtime, creates or reuses Clang interfaces, and completes them lazily through the external AST source and `FinishDecl`.

## Dependencies
The header depends on `DeclVendor`, `ObjCLanguageRuntime`, `TypeSystemClang`, and Clang declaration types through forward declarations and included LLDB/Clang plugin headers.

## Integration points
The vendor supplies runtime Objective-C types to expression parsing, type scavenging, and Clang AST completion. It is a friend of `AppleObjCExternalASTSource`, allowing the external source to complete declarations.

## Risks
The vendor stores raw `clang::ObjCInterfaceDecl *` values owned by the Clang AST context. Correctness depends on the AST context lifetime matching the vendor. ISA mappings can become stale if runtime class data changes without cache invalidation at a higher layer.

## Test/Build Signals
Build coverage is through the Apple Objective-C runtime plugin. Tests should validate lookup by class name, repeated lookup cache behavior, lazy completion, and generated method/ivar declarations.
