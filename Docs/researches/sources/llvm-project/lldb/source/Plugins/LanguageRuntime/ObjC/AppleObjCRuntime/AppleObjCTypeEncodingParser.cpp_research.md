# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCTypeEncodingParser.cpp

## Purpose

This file implements parsing of Apple Objective-C runtime type encodings into Clang `QualType`/LLDB `CompilerType` values. It lets LLDB turn encoded ivar and method type strings into usable types for display, data formatting, and limited expression-evaluator interoperation.

## Important APIs/data structures

- `AppleObjCTypeEncodingParser` derives from `ObjCLanguageRuntime::EncodingToType`.
- `RealizeType` is the public entry point and returns a `CompilerType` for an encoding string.
- `BuildType` dispatches on Objective-C encoding tokens such as scalar types, pointers, arrays, structs, unions, Objective-C object pointers, classes, selectors, const, bitfields, and unknown types.
- `BuildAggregate` builds Clang record types for both structs and unions.
- `BuildObjCObjectPointerType` handles `@` and quoted class names such as `@"NSString"`.
- `StructElement` stores a parsed field name, field type, and optional bitfield width.
- Helper functions `popChar`, `ReadStructName`, `ReadQuotedString`, and `ReadNumber` advance a mutable `llvm::StringRef` lexer.

## Control flow

Construction creates a scratch `TypeSystemClang` if one does not already exist in the base `EncodingToType` state. `RealizeType` wraps the input string in a lexer and calls `BuildType`.

`BuildType` first recognizes recursive constructs such as structs, arrays, unions, and Objective-C object pointers. For scalar encodings, it consumes one token and returns the corresponding Clang builtin type. Pointer, const, bitfield, and unknown encodings recurse or apply qualifiers as needed.

Structs and unions flow through `BuildAggregate`: consume the opener, read the name, require `=`, parse elements until the closer, skip actual construction for templated names, then create a Clang record type, add named or generated fields, and complete the definition. Arrays read the numeric bound, parse one element type, require the closing token, and create an LLDB array type.

Object pointer parsing consumes `@`, optionally reads a quoted string, and then disambiguates quoted class names from quoted field names by peeking at the following token. For expression use, a real quoted class name is resolved through the runtime declaration vendor and returned as a pointer type. Otherwise the parser returns `id`, intentionally deferring precision to dynamic typing.

## Dependencies

The implementation depends on Objective-C encoding constants, `ObjCLanguageRuntime`, `TypeSystemClang`, `ClangUtil`, Clang `ASTContext`, LLDB target/process access through the runtime, and LLDB logging. It uses the runtime's `DeclVendor` to resolve Objective-C class names for expression contexts.

## Integration points

`AppleObjCRuntimeV2::GetEncodingToType` creates this parser and exposes it through the `ObjCLanguageRuntime` interface. Class descriptors and other runtime metadata consumers can ask it to realize encoded field or method types. The parser relies on `AppleObjCRuntimeV2` or another Objective-C runtime implementation to provide process, target, and declaration-vendor access.

## Risks

The parser is permissive but incomplete. It intentionally bails out on templated aggregate names, treats non-expression object pointers as `id`, and treats `^?` as `void *` outside expression contexts. Quoted string disambiguation is subtle because runtime encodings can place field names next to object encodings. Malformed encodings can leave the lexer partially consumed and return null types. Forward-declared Objective-C classes without definitions fall back to `id` after logging and asserting in debug builds.

## Test/build signals

Build coverage comes through `lldbPluginAppleObjCRuntime`. Useful behavioral signals include successful realization of scalar, pointer, const, array, struct, union, bitfield, `id`, `Class`, `SEL`, `@"ClassName"`, nested aggregate, and malformed encoding cases. Expression-context tests should verify class-name resolution and generic-name truncation before lookup.
