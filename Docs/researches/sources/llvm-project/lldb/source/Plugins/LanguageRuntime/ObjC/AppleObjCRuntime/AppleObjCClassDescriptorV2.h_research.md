# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCClassDescriptorV2.h

## Purpose
Declares the Objective-C v2 class descriptor used by Apple's Objective-C runtime plugin, plus a descriptor for tagged pointers.

## Important APIs and Data Structures
`ClassDescriptorV2` derives from `ObjCLanguageRuntime::ClassDescriptor` and exposes class name, superclass, metaclass, implementation language, instance size, ISA, `Describe`, and ivar access. It declares nested structures matching Objective-C v2 runtime memory layouts for classes, class read-only/read-write data, method lists, methods, ivar lists, ivars, and relative method lists. `iVarsStorage` lazily caches ivar descriptors under a recursive mutex. `ClassDescriptorV2Tagged` represents tagged pointers and exposes payload, info bits, and signed/unsigned value bits.

## Control flow
Only `AppleObjCRuntimeV2` is intended to construct `ClassDescriptorV2`, keeping descriptors in runtime caches. Public descriptor calls lazily read process memory through private helpers and the owning runtime. Tagged pointer descriptors bypass ISA-backed class data and return stored payload-derived metadata.

## Dependencies
The header depends on `AppleObjCRuntimeV2`, `ObjCLanguageRuntime`, LLDB enumerations and private types, `<mutex>`, and standard containers.

## Integration points
Descriptors are consumed by Objective-C dynamic typing, data formatters, declaration vending, and class hierarchy traversal. The `Describe` callback API is the bridge from runtime metadata to Clang AST synthesis.

## Risks
The nested structs encode runtime ABI layout assumptions; changes in Apple's runtime require careful updates. The `ClassDescriptorV2Tagged` pointer-size field defaults to zero in this header, so users rely on valid payload/name behavior rather than ordinary object sizing.

## Test/Build Signals
Compile coverage comes from the Apple Objective-C runtime plugin. Tests should exercise normal classes, metaclasses, superclasses, ivars, tagged pointer descriptors, Swift implementation language flags, and callback-based declaration construction.
