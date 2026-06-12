# Research: sources/gcc/libobjc/objc-private/module-abi-8.h

## Purpose
`objc-private/module-abi-8.h` describes the compiler-emitted metadata layout for GNU Objective-C ABI version 8. It is the structural bridge between object files produced by the compiler and the runtime loader in `init.c`.

## Important APIs/Data Structures
The header defines `struct objc_static_instances`, `struct objc_symtab`, `struct objc_module`, `struct objc_ivar`, `struct objc_ivar_list`, `struct objc_method`, `struct objc_method_list`, `struct objc_method_description_list`, `struct objc_protocol`, `struct objc_protocol_list`, `struct objc_class`, and `struct objc_category`. It also defines class-state macros such as `CLS_ISMETA`, `CLS_ISCLASS`, `CLS_ISRESOLV`, `CLS_SETRESOLV`, `CLS_ISINITIALIZED`, `CLS_SETINITIALIZED`, `CLS_IS_IN_CONSTRUCTION`, and class-number packing macros `CLS_GETNUMBER`/`CLS_SETNUMBER`.

## Control Flow
The header contains no executable logic beyond macros, but those macros encode state transitions used throughout the runtime. Consumers read modules from the top-level `struct objc_module`, descend into the symbol table, then walk class, category, selector-reference, protocol, and static-instance metadata according to the counts and trailing arrays documented here.

## Dependencies
It depends on base Objective-C types such as `id`, `Class`, `SEL`, `IMP`, and `size_t`, which must be defined before inclusion. It also references `struct sarray`, tying class dispatch tables to the sparse-array definitions in `objc-private/sarray.h`.

## Integration Points
`init.c`, `ivars.c`, `methods.c`, `encoding.c`, and `gc.c` all consume structures from this header directly. Public class-like interfaces in `objc/Object.h`, `objc/Protocol.h`, and `objc/NXConstStr.h` ultimately correspond to instances whose low-level layout is represented here.

## Risks
This header is ABI-critical: any mismatch between compiler-emitted metadata and these structure definitions breaks module loading, method lookup, ivar offsets, or protocol registration. The packed state-bit macros are also delicate because they share the `info` field between flags and the class number.

## Test/Build Signals
A correct build means `sizeof(struct objc_module)` and related layouts match what the compiler encoded, which `init.c` explicitly sanity-checks at runtime. Healthy runtime behavior includes successful module loading, class initialization, and metadata traversal without aborts or offset mismatches.
