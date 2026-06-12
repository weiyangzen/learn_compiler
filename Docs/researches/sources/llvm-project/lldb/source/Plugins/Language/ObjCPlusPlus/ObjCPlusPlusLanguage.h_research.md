# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjCPlusPlus/ObjCPlusPlusLanguage.h

## Purpose
Declares the `ObjCPlusPlusLanguage` class implementing LLDB's `Language` interface for Objective-C++.

## Important APIs and Data Structures
`ObjCPlusPlusLanguage` derives from `Language`, reports `eLanguageTypeObjC_plus_plus`, returns `main` for the entry point, `self` for the instance name, and `nil` for nil references. It declares `IsSourceFile`, plugin lifecycle functions, `CreateInstance`, `GetBooleanFromString`, and plugin-name accessors.

## Control flow
LLDB creates this language object through the static factory registered by `Initialize`. Once instantiated, calls through the `Language` interface provide source classification, expression convention values, and boolean parsing.

## Dependencies
The header depends on `lldb/Target/Language.h` and `lldb-private.h`. It uses `llvm::StringRef`, `std::optional`, and LLDB language type enums.

## Integration points
The class plugs into LLDB's language registry and shares conventions with both Objective-C (`self`, `nil`, `YES`/`NO`) and C++ (`true`/`false`, `.mm` source files).

## Risks
The header exposes a compact interface with no formatter or runtime overrides, so Objective-C++ behavior relies on separate Objective-C and C++ language/runtime components for richer features.

## Test/Build Signals
Compile coverage comes from `lldbPluginObjCPlusPlusLanguage`. Tests should validate factory creation, plugin naming, source suffix handling, nil summary string, and accepted boolean spellings.
