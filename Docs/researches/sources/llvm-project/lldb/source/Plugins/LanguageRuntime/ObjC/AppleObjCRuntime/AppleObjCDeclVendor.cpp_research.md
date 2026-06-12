# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCDeclVendor.cpp

## Purpose
Implements a declaration vendor that synthesizes Clang Objective-C interface declarations from Apple Objective-C runtime metadata.

## Important APIs and Data Structures
The file defines `AppleObjCExternalASTSource`, `AppleObjCDeclVendor`, and helper `ObjCRuntimeMethodType`. The vendor owns a scratch `TypeSystemClang`, runtime encoding-to-type realizer, external AST source, and ISA-to-interface map. `ObjCRuntimeMethodType` parses Objective-C runtime type encodings into return, self/cmd, and argument type strings and builds `clang::ObjCMethodDecl` objects.

## Control flow
`FindDecls` first checks the vendor AST for an existing interface. If absent, it asks the runtime for an ISA by class name, creates an incomplete `ObjCInterfaceDecl`, stores ISA metadata on it, and returns the compiler declaration. External AST callbacks call `FinishDecl`, which marks the interface complete, asks the class descriptor to `Describe` itself, wires superclass declarations, adds method declarations, and adds ivar declarations from runtime metadata.

## Dependencies
The implementation depends on `ObjCLanguageRuntime`, `TypeSystemClang`, Clang AST declarations and external AST source APIs, runtime type encoding realization, LLDB logging, and descriptor callback contracts.

## Integration points
Objective-C expression parsing and type lookup can ask this `DeclVendor` for runtime-only classes. `AppleObjCRuntimeV1` and v2 runtimes may vend or consume this behavior through their `GetDeclVendor` implementations, and `ObjCLanguage` type scavenging can query it.

## Risks
Runtime method type parsing has a fixed step limit and simplified state machine. Failed type realization drops individual methods or ivars. `FinishDecl` relies on descriptor `Describe`; runtimes with incomplete descriptor support cannot provide rich declarations. Generated declarations are implicit and source-location-free.

## Test/Build Signals
Tests should ask LLDB expressions to reference Objective-C classes, methods, ivars, and superclass relationships that are present only in the runtime. Method encoding edge cases and external AST completion should be covered.
