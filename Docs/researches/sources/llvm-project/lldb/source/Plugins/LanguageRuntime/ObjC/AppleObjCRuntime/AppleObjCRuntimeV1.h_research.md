# Research: sources/llvm-project/lldb/source/Plugins/LanguageRuntime/ObjC/AppleObjCRuntime/AppleObjCRuntimeV1.h

## Purpose
Declares the Apple Objective-C v1 runtime plugin and its v1 class descriptor.

## Important APIs and Data Structures
`AppleObjCRuntimeV1` derives from `AppleObjCRuntime` and declares plugin lifecycle methods, `CreateInstance`, plugin naming, RTTI helpers, tagged pointer obfuscator, dynamic type lookup, object checker creation, runtime version reporting, ISA map updating, declaration vendor retrieval, exception resolver creation, and ISA hash table access. `ClassDescriptorV1` implements class name, superclass, metaclass, validity, tagged pointer rejection, instance size, ISA, and `Describe`. `HashTableSignature` records count, bucket count, and bucket pointer.

## Control flow
The runtime is constructed only by its factory after runtime-version detection. Subclass overrides provide v1-specific dynamic type naming and ISA cache population while inherited shared behavior handles common Objective-C runtime operations.

## Dependencies
The header depends on `AppleObjCRuntime`, `ObjCLanguageRuntime`, and LLDB private types for process, value objects, utility functions, breakpoints, and declaration vendors.

## Integration points
This class plugs into the Objective-C language runtime registry as `apple-objc-v1`. Its class descriptors are consumed by generic Objective-C runtime code and data formatter dynamic type paths.

## Risks
V1 support is intentionally narrower than v2: no tagged pointers, no metaclass descriptor, `Describe` support is absent in the implementation, and declaration vending is not provided. Cache update correctness depends on `HashTableSignature` and old runtime hash table structure.

## Test/Build Signals
Build coverage comes from the Apple Objective-C runtime plugin. Runtime tests should cover factory selection, class descriptor validity, superclass lookup, dynamic type name return, object checker generation, and ISA hash cache refresh.
