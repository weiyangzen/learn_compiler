# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/ObjCLanguageRuntime.h

## Purpose
This header declares LLDB's abstract Objective-C language runtime interface and the shared cache/data model used by runtime-specific implementations.

## Important APIs/data structures
Key declarations include `ObjCLanguageRuntime`, `ObjCRuntimeVersions`, `ClassDescriptor`, `EncodingToType`, `ObjCExceptionPrecondition`, and `TaggedPointerVendor`. The class owns method implementation caches, ISA-to-descriptor and hash-to-ISA maps, complete-class positive and negative caches, a type-size cache, and helper key types `ClassAndSel` and `ClassAndSelStr`.

## Control flow
Clients obtain the runtime through `ObjCLanguageRuntime::Get(Process&)`. Concrete implementations populate descriptor maps through `AddClass` and override `UpdateISAToDescriptorMapIfNeeded`. Public lookup APIs read caches, refresh descriptors when needed, and return class descriptors, ISA values, superclass ISAs, runtime types, tagged-pointer vendors, or Objective-C exception preconditions.

## Dependencies
The header depends on LLDB `LanguageRuntime`, `BreakpointPrecondition`, `CompilerType`, `Type`, `ConstString`, `ThreadSafeDenseMap`, `Process`, and LLVM dense maps/vectors/casting.

## Integration points
It is the base contract for Apple and GNUstep Objective-C runtime plugins. It also integrates with LLDB plugin identity/RTTI, type systems, breakpoint preconditions, expression utility functions, Objective-C tagged pointers, and command code allowed to dump the class table through a friend declaration.

## Risks
The abstract API exposes many virtual hooks; concrete runtime implementations must keep cache invalidation, pointer validation, and descriptor population consistent. `ClassDescriptor` lazy KVO/CF checks depend on class names. Hash-based class lookup must still handle collisions by confirming descriptor class names.

## Test/build signals
Compilation validates the shared runtime contract against concrete subclasses. Runtime tests should cover descriptor lookup, tagged pointers, Swift-backed ObjC classes, exception breakpoint option handling, type-size calculation, and cache invalidation after symbol loads or process stops.
