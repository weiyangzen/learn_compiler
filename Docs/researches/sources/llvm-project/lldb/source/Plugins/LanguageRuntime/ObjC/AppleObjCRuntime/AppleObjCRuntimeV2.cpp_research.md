# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntimeV2.cpp

## Purpose

This file implements LLDB's Apple Objective-C version 2 language runtime plugin. It is responsible for discovering and caching Objective-C classes, resolving dynamic Objective-C types, handling non-pointer ISA and tagged pointer encodings, exposing Objective-C runtime commands, creating object-validity utility functions, reading Objective-C metadata from the dynamic runtime and dyld shared cache, and registering an exception stack frame recognizer.

The implementation is runtime-facing: it reads process memory, runs injected utility expressions in the inferior, consults libobjc symbols, and maintains LLDB-side descriptor caches used by dynamic values, expression evaluation, stepping, and synthetic Objective-C data.

## Important APIs/data structures

- `AppleObjCRuntimeV2` implements the concrete plugin registered as `apple-objc-v2`.
- `RuntimeGlobalSymbolSpec` and `RuntimeGlobalSymbolResult` describe batched runtime-symbol reads, including whether the global's address or pointee value is needed.
- The embedded C utility functions `__lldb_apple_objc_v2_get_dynamic_class_info`, `...2`, `...3`, and `__lldb_apple_objc_v2_get_shared_cache_class_info` run in the target process to enumerate runtime class metadata.
- `RemoteNXMapTable` parses and iterates the remote `gdb_objc_realized_classes` hash table.
- `HashTableSignature` tracks class hash-table count, bucket count, and bucket pointer to avoid redundant cache refreshes.
- `DynamicClassInfoExtractor` chooses between `gdb_objc_realized_classes`, `objc_copyRealizedClassList`, and `objc_getRealizedClassList_trylock`.
- `SharedCacheClassInfoExtractor` reads class information baked into `__objc_opt_ro` in the shared cache.
- `SharedCacheImageHeaders` tracks loaded shared-cache image bits from `objc_debug_headerInfoRWs`.
- `TaggedPointerVendorLegacy`, `TaggedPointerVendorRuntimeAssisted`, and `TaggedPointerVendorExtended` classify tagged pointers and produce `ClassDescriptorV2Tagged` instances.
- `NonPointerISACache` decodes masked or indexed non-pointer ISA values into real class pointers.
- `CommandObjectMultiwordObjC` adds `language objc class-table dump` and `language objc tagged-pointer info`.
- `ObjCExceptionThrowFrameRecognizer` recognizes Objective-C exception throw frames and synthesizes the thrown object argument.

## Control flow

Plugin lifecycle starts in `Initialize`, which registers the runtime plugin, Objective-C commands, and exception breakpoint precondition. `CreateInstance` asks the base Apple runtime for the Objective-C runtime version and constructs `AppleObjCRuntimeV2` only for Apple ObjC V2. The constructor records feature availability by probing libobjc symbols, creates the tagged pointer vendor, warns about in-memory shared cache fallback, and registers the exception frame recognizer.

Dynamic type lookup flows through `GetDynamicTypeAndAddress`. It validates process ownership, asks the base Objective-C logic for a non-KVO class descriptor, sets the object address, and fills `TypeAndOrName` from an existing `TypeSP`, the incomplete class cache, or the declaration vendor.

Class cache refresh starts in `UpdateISAToDescriptorMapIfNeeded`. It records the process stop ID, checks both the realized-class generation counter and the `RemoteNXMapTable` signature, then calls the dynamic extractor. Until shared-cache data is successfully loaded, it also calls `SharedCacheClassInfoExtractor::UpdateISAToDescriptorMap` and emits warnings when helper execution is unsafe, fails, or returns suspiciously few classes.

Dynamic enumeration allocates target memory for packed `ClassInfo` entries, writes utility function arguments, runs the helper expression with utility-expression options, reads the output buffer, and passes it to `ParseClassInfoArray`. Shared-cache enumeration follows the same pattern but also discovers the relative selector base and loops until the fixed-size buffer is not filled.

ISA and tagged-pointer resolution are layered. `GetClassDescriptorFromISA` first lets `NonPointerISACache` decode non-pointer ISA values, then falls back to the base descriptor map. `GetClassDescriptorImpl` handles base-class value objects, tagged pointers, object ISA reads, ABI code-address fixups, and logging for cache misses. Tagged pointer vendors read runtime masks/class tables when possible and fall back to Foundation-version heuristics for older runtimes.

## Dependencies

The implementation depends on LLDB core plugin, process, target, ABI, expression, symbol, debugger, command, data extraction, and value-object facilities. It uses Clang scratch type systems to compile utility functions and construct function callers. It depends on adjacent Apple Objective-C runtime files for class descriptors, declaration vendor, trampoline handling, and type encoding parsing. It also relies on libobjc/CoreFoundation symbols such as `gdb_objc_realized_classes`, `objc_debug_isa_*`, `objc_debug_taggedpointer_*`, `objc_debug_realized_class_generation_count`, `objc_debug_headerInfoRWs`, `class_getName`, and `kCFBoolean*`.

## Integration points

This file integrates with `ObjCLanguageRuntime` descriptor and method caches, dynamic value resolution, `AppleObjCDeclVendor`, `ClassDescriptorV2`, LLDB command registration, exception breakpoint handling, stack frame recognition, process module-load notifications, shared-cache metadata, and the expression engine. `GetEncodingToType` connects Objective-C runtime type encodings to `AppleObjCTypeEncodingParser`. `ModulesDidLoad` delegates to the base Apple runtime and invalidates shared-cache image-header state.

## Risks

Many paths depend on private libobjc debug symbols and exact remote memory layouts, so OS/runtime drift can reduce type fidelity. Utility expressions require a safe expression-execution thread; when target code cannot run, class discovery is delayed or incomplete. Target memory allocations and deallocations are error-prone and must stay balanced, especially in shared-cache and dynamic class extraction. Non-pointer ISA and tagged-pointer decoding depend on masks read from the inferior and can misclassify values if symbols are absent or stale. Cache refresh logic relies on generation counts and hash-table signatures; missed changes could leave stale class descriptors. Warning thresholds are heuristic and may be noisy for small programs or unusual runtime images.

## Test/build signals

Build coverage comes through `lldbPluginAppleObjCRuntime` in the adjacent CMake file. Runtime smoke signals include successful plugin registration, `language objc class-table dump`, `language objc tagged-pointer info`, Objective-C dynamic type display, Objective-C exception breakpoint recognition, and stepping/expression behavior in Apple ObjC programs. Useful failure signals include warnings about inability to execute support code, missing shared-cache class data, missing expanded shared cache, or absent implementation lookup symbols.
