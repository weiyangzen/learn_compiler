# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCTypeEncodingParser.h

## Purpose

This header declares the Apple Objective-C type encoding parser, an `ObjCLanguageRuntime::EncodingToType` implementation that converts Objective-C runtime encoding strings into Clang-backed LLDB types.

## Important APIs/data structures

- `AppleObjCTypeEncodingParser(ObjCLanguageRuntime &runtime)` stores the runtime used for target context and declaration lookup.
- `RealizeType(TypeSystemClang &ast_ctx, const char *name, bool for_expression)` is the public override.
- `StructElement` captures parsed aggregate fields, including optional bitfield size.
- Private recursive builders cover scalar/general types, structs, unions, aggregates, arrays, Objective-C object pointer types, numbers, quoted strings, and struct names.

## Control flow

Callers invoke `RealizeType` with a Clang type system and encoding text. The implementation uses `BuildType` as a recursive descent parser, delegating to specialized helpers for bracketed constructs and quoted Objective-C class names.

## Dependencies

The header depends on Objective-C encoding constants, `ObjCLanguageRuntime`, LLDB private declarations, and Clang `ASTContext`. It stores a reference to the owning Objective-C runtime.

## Integration points

`AppleObjCRuntimeV2` exposes instances through `GetEncodingToType`. Class descriptor code can use the parser to convert ivar or method encodings into displayable or expression-usable `CompilerType` values.

## Risks

The parser mutates `llvm::StringRef` inputs as cursors, so every helper must leave the cursor in a coherent state on failure. Expression-mode behavior can require declaration-vendor availability. Aggregate construction depends on Clang record APIs and correct Objective-C encoding delimiters.

## Test/build signals

Compilation validates the parser override against `ObjCLanguageRuntime::EncodingToType`. Tests should cover nested aggregates, field names, bitfields, quoted Objective-C class names, arrays, pointers, const types, and invalid encodings.
