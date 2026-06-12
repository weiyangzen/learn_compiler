# Research: sources/llvm-project/lldb/source/Plugins/Language/ObjC/ObjCLanguage.h

## Purpose
Declares LLDB's `ObjCLanguage` plugin interface and the nested `ObjCMethodName` helper used to reason about Objective-C method names.

## Important APIs and Data Structures
`ObjCLanguage` derives from `Language` and returns `eLanguageTypeObjC`, `main` as the user entry point, `self` as the instance name, and `nil` as the nil summary string. It declares method variant lookup, function-name classification, symbol-language filtering, formatter access, formatter match discovery, type scavenging, prefix/suffix formatting hints, nil-reference detection, source-file matching, plugin lifecycle methods, selector/method-name predicates, Objective-C boolean parsing, and throw exception breakpoint support. `ObjCMethodName` stores the full name and a method kind enum for class, instance, or unspecified methods.

## Control flow
Callers use static `Create` on `ObjCMethodName` to parse a candidate string, then inspect class/category/selector slices or request a category-stripped full name. LLDB calls the virtual `Language` overrides during source classification, symbol lookup, expression handling, formatting, and runtime support.

## Dependencies
The header depends on `lldb/Target/Language.h`, `ConstString`, `lldb-private.h`, and standard string/vector support. It refers to LLDB abstractions such as `Mangled`, `ValueObject`, `CompilerType`, `FormattersMatchCandidate`, and `TypeCategoryImplSP`.

## Integration points
`ObjCLanguage` is the language-facing front end for Objective-C runtime behavior. It connects plugin registration, debugger expression conventions, data visualization, symbol lookup, and exception breakpoint capability behind LLDB's `Language` interface.

## Risks
The nested parser exposes `StringRef` slices into the stored `std::string`, so consumers must not outlive the `ObjCMethodName` object. Static predicate helpers are permissive by design and should not be treated as full Objective-C grammar validation.

## Test/Build Signals
Compile coverage is through the Objective-C language plugin. Tests should exercise method parsing with class methods, instance methods, categories, selectors without explicit `+` or `-`, invalid names, `.m`/`.M`/`.h` file recognition, and `YES`/`NO` boolean conversion.
