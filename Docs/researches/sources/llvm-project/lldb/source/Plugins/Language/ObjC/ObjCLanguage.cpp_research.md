# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/ObjCLanguage.cpp

## Purpose
Implements LLDB's Objective-C language plugin behavior: plugin registration, Objective-C method-name parsing, symbol-name classification, default Objective-C data formatters, dynamic formatter candidate lookup, type scavenging, nil detection, source-file recognition, and Objective-C boolean parsing.

## Important APIs and Data Structures
The file defines `LLDB_PLUGIN_DEFINE(ObjCLanguage)` and implements `ObjCLanguage::Initialize`, `Terminate`, and `CreateInstance` for `eLanguageTypeObjC`. `ObjCLanguage::ObjCMethodName` parses names like `-[Class selector:]` or `[Class(Category) selector:]` and exposes class, category, selector, and category-stripped variants. Formatter-related APIs include `LoadObjCFormatters`, `LoadCoreMediaFormatters`, `GetFormatters`, `GetPossibleFormattersMatches`, `GetFormatterPrefixSuffix`, and nested `TypeScavenger` implementations.

## Control flow
Initialization registers the plugin with `PluginManager`; creation returns an `ObjCLanguage` only for Objective-C. Method-name handling first validates shape, then derives method variants used by lookup. Formatter setup is lazy via `llvm::call_once`: LLDB obtains the `objc` type category and loads CoreMedia and Foundation/AppKit/CoreFoundation summaries and synthetic children. Dynamic formatter matching checks whether a `ValueObject` can have an Objective-C dynamic type, asks `ObjCLanguageRuntime` for a class descriptor, and returns a candidate using the runtime class name and type.

## Dependencies
This implementation depends on LLDB's plugin manager, data formatter infrastructure, `ValueObject`, Clang type utilities, Objective-C language runtime, persistent Clang modules, and formatter providers from `lldb_private::formatters`.

## Integration points
The language plugin integrates with symbol lookup through `GetFunctionNameInfo`, with data visualization through the `objc` formatter category, with expression/type lookup through runtime, module, and debug-info scavengers, and with exception support through `SupportsExceptionBreakpointsOnThrow`.

## Risks
Method parsing is intentionally shape-based and accepts names before all separators are fully validated, so malformed but method-looking names may be classified as Objective-C. Formatter registration has broad type-name coverage and is sensitive to framework private class names. Dynamic formatter matching depends on process runtime availability and Clang type classification.

## Test/Build Signals
Build coverage comes from the Objective-C language plugin target. Useful behavioral tests are Objective-C symbol lookup, selector breakpoint lookup, data formatter output for Foundation/CoreFoundation values, nil pointer display, and dynamic formatter matching when an Objective-C runtime is present.
