# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntimeV2.h

## Purpose

This header declares LLDB's Apple Objective-C V2 runtime plugin interface and its private helper classes. It defines the public runtime API used by LLDB to resolve dynamic Objective-C values, query class descriptors, handle tagged pointers, read CoreFoundation boolean globals, track shared-cache state, and expose Objective-C-specific data.

## Important APIs/data structures

- `AppleObjCRuntimeV2` derives from `AppleObjCRuntime` and advertises plugin name `apple-objc-v2`.
- Public overrides include `CreateInstance`, `GetDynamicTypeAndAddress`, `CreateObjectChecker`, `GetByteOffsetForIvar`, `UpdateISAToDescriptorMapIfNeeded`, `GetClassDescriptor`, `GetClassDescriptorFromISA`, `GetDeclVendor`, `LookupRuntimeSymbol`, `GetEncodingToType`, `IsTaggedPointer`, `ModulesDidLoad`, and `GetLanguageSpecificData`.
- `HashTableSignature` remembers the remote class hash table's shape for incremental cache updates.
- `NonPointerISACache` decodes non-pointer and indexed ISA forms into actual Objective-C class pointers.
- `TaggedPointerVendorV2` is the common base for Apple tagged-pointer handling. `TaggedPointerVendorRuntimeAssisted`, `TaggedPointerVendorExtended`, and `TaggedPointerVendorLegacy` cover runtime-symbol, extended-tag, and heuristic decoding.
- `DescriptorMapUpdateResult` standardizes class-cache update outcomes: fail, success, or retry.
- `ClassInfoExtractor`, `DynamicClassInfoExtractor`, and `SharedCacheClassInfoExtractor` encapsulate class discovery from live runtime tables and shared cache metadata.
- `SharedCacheImageHeaders` caches loaded-image bits and a version counter from runtime header metadata.

## Control flow

The public runtime methods are the entry points called by LLDB subsystems. Dynamic value lookup calls class descriptor methods. Descriptor refresh calls `UpdateISAToDescriptorMapIfNeeded`, which delegates to the dynamic and shared-cache extractors. ISA lookup passes through `GetNonPointerIsaCache` lazily, creating `NonPointerISACache` on first use. Tagged pointer classification goes through `m_tagged_pointer_vendor_up`, created during runtime construction. Shared-cache image state is lazily created by `IsSharedCacheImageLoaded` or `GetSharedCacheImageHeaderVersion`.

## Dependencies

The header depends on `AppleObjCRuntime.h`, `ObjCLanguageRuntime.h`, LLDB private forward declarations, and LLVM containers such as `BitVector` and `SmallSet`. It forward-declares `RemoteNXMapTable`, whose implementation lives in the `.cpp` file.

## Integration points

The class is consumed through `LanguageRuntime` and `ObjCLanguageRuntime` polymorphic APIs. It integrates with class descriptors, declaration vendors, tagged pointer vendors, Objective-C type-encoding realization, LLDB module-load notifications, and shared-cache image tracking. `ClassDescriptorV2` is a friend so it can reach runtime internals needed for metadata interpretation.

## Risks

The private helper declarations expose several tightly coupled runtime assumptions: ISA masks, tagged pointer masks, shared-cache layouts, and dynamic helper selection. Lazy caches need correct invalidation when modules load or runtime generation counters change. Because the implementation stores process-specific addresses and module weak pointers, misuse across process lifetime boundaries could produce stale lookups.

## Test/build signals

Successful compilation of `lldbPluginAppleObjCRuntime` verifies the declared interfaces match their implementations and base-class contracts. Runtime tests should exercise dynamic type resolution, class table cache updates, non-pointer ISA decoding, tagged pointer reporting, shared-cache image-load checks, and CoreFoundation boolean lookups.
