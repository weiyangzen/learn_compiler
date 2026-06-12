# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/ObjCLanguageRuntime.cpp

## Purpose
This file implements shared Objective-C language-runtime behavior for LLDB. It provides class descriptor lookup, method implementation caches, complete-class type discovery, runtime type resolution, basic exception-breakpoint preconditions, and utility logic used by concrete Objective-C runtime plugins.

## Important APIs/data structures
The implementation centers on `ObjCLanguageRuntime`, `ClassDescriptorSP`, `ISAToDescriptorMap`, `HashToISAMap`, `CompleteClassMap`, and method caches keyed by class plus selector address or selector string. `GetRuntimeType`, `GetTypeBitSize`, `LookupInCompleteClassCache`, `GetClassDescriptorFromISA`, and `GetClassDescriptorFromClassName` are the main behavior-bearing APIs.

## Control flow
Construction initializes lazy flags and caches. Class lookup refreshes the ISA descriptor map when the process stop ID changes, then searches by hash or linear class-name scan. Runtime type lookup first tries complete debug-info classes, then Clang modules, then runtime declaration vendors. Value-object descriptor lookup reads the object's ISA pointer from process memory and maps it to a descriptor.

## Dependencies
The file depends on LLDB target/process/module/type APIs, `TypeSystemClang`, expression persistent state, `ABISP`, symbol lookup, `ThreadSafeDenseMap`, LLVM `StringRef`, and `djbHash`.

## Integration points
Concrete ObjC runtime implementations override library detection, ISA map updates, object checker creation, runtime version, and encoding-to-type behavior. The class plugs into `LanguageRuntime`, expression type completion, frame-variable filtering for `self`/`_cmd`, symbol-load invalidation, and LLDB stepping through Objective-C dispatch caches.

## Risks
Descriptor caches can become stale if stop-ID tracking or module load invalidation misses a runtime mutation. `GetTypeBitSize` infers class size from ivar offsets, so empty or incomplete runtime metadata returns no size. KVO unwrapping relies on class naming and superclass validity. Runtime type lookup assumes Clang-backed ObjC types and declaration vendors.

## Test/build signals
Build coverage comes from the ObjC language runtime library target that includes this file. Useful tests exercise Objective-C dynamic type completion, KVO object display, selector stepping caches, class lookup by name/ISA, and expression evaluation involving imported ObjC module types.
