# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntimeV1.cpp

## Purpose
Implements the legacy Apple Objective-C v1 runtime plugin, focused on minimal dynamic type names, v1 class descriptor construction, exception resolver creation, object checker utility code, and ISA-to-descriptor cache population from the v1 runtime hash table.

## Important APIs and Data Structures
Key APIs are `CreateInstance`, `Initialize`, `Terminate`, `GetDynamicTypeAndAddress`, `CreateExceptionResolver`, `CreateObjectChecker`, `ClassDescriptorV1`, `GetISAHashTablePointer`, `UpdateISAToDescriptorMapIfNeeded`, and `GetDeclVendor`. `ClassDescriptorV1` stores name, ISA, parent ISA, validity, process weak pointer, and instance size. `HashTableSignature` tracks changes to the v1 `NXHashTable`.

## Control flow
`CreateInstance` only creates the runtime for Objective-C when `AppleObjCRuntime::GetObjCVersion` reports v1. Dynamic type lookup asks for a class descriptor and returns only the class name at the object's pointer address. `ClassDescriptorV1::Initialize` reads the v1 class structure from process memory to get isa, superclass, name, and instance size. `UpdateISAToDescriptorMapIfNeeded` locates `_objc_debug_class_hash`, reads buckets, creates descriptors for each ISA, and caches them.

## Dependencies
The file depends on the shared `AppleObjCRuntime`, Objective-C declaration vendor header, trampoline handler, LLDB plugin manager, process memory APIs, symbol lookup, breakpoint resolver names, utility function creation, and Clang type-system support.

## Integration points
The v1 runtime registers as `apple-objc-v1` and uses the shared Apple runtime for object descriptions, module detection, trampolines, and exception breakpoint management. It feeds the generic Objective-C runtime's ISA-to-descriptor cache through `AddClass`.

## Risks
The v1 descriptor does not implement `Describe`, so method and ivar declaration synthesis is unavailable through this path. Hash table reading assumes old `NXHashTable` layout and 32-bit bucket entries. `GetDeclVendor` returns `nullptr`, limiting runtime type scavenging for v1.

## Test/Build Signals
Tests require a target using Objective-C v1 runtime metadata. Useful signals are plugin selection via `__OBJC` section, class-name dynamic values, object checker compilation, exception resolver symbol selection, and ISA cache population from `_objc_debug_class_hash`.
