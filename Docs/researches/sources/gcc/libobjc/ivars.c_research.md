# Research: sources/gcc/libobjc/ivars.c

## Purpose
`ivars.c` implements runtime ivar and property-adjacent reflection helpers for the GNU Objective-C ABI-8 runtime. It exposes lookup, read/write, copy-list, and dynamic-ivar-addition behavior over `struct objc_ivar` metadata.

## Important APIs/Data Structures
Key entry points are `class_getInstanceVariable`, `class_getClassVariable`, `object_getIndexedIvars`, `object_getInstanceVariable`, `object_setInstanceVariable`, `object_getIvar`, `object_setIvar`, `ivar_getName`, `ivar_getOffset`, `ivar_getTypeEncoding`, `class_copyIvarList`, and `class_addIvar`. The file also contains placeholder property APIs (`property_getName`, `property_getAttributes`, `class_getProperty`, `class_copyPropertyList`, `class_getIvarLayout`, `class_getWeakIvarLayout`, `class_setIvarLayout`, `class_setWeakIvarLayout`) that currently return `NULL`, `0`, or no-op.

## Control Flow
Lookup APIs walk the current class and then superclasses unless the class is still marked `CLS_IS_IN_CONSTRUCTION`. Accessor-style routines compute byte offsets from `object` plus `ivar_offset` and read or write the stored `id` directly. `class_addIvar` validates the class state and name uniqueness, reallocates or creates the ivar list, copies the name/type strings, computes aligned placement from `instance_size`, and extends the class's instance size.

## Dependencies
The implementation depends on runtime metadata from `objc-private/module-abi-8.h`, class-state flags and global declarations from `objc-private/runtime.h`, thread header inclusion for consistency with runtime code, and allocation helpers from `objc/runtime.h`/`memory.c`. String comparison and heap allocation use the C library.

## Integration Points
Dynamic class construction in the broader runtime uses `CLS_IS_IN_CONSTRUCTION` and `class_addIvar` to mutate class layouts before registration. Reflection callers consume the same `struct objc_ivar` objects whose type encodings are parsed by `encoding.c` and whose GC visibility may later be altered by `gc.c`.

## Risks
Direct field reads and writes assume ivars hold object pointers; there is no type-aware marshalling here. Property APIs are explicit stubs for this ABI, so higher-level code expecting modern Objective-C property metadata will observe incomplete behavior unless another layer compensates.

## Test/Build Signals
Runtime confidence comes from correct superclass traversal, stable offsets after dynamic ivar addition, and `class_copyIvarList` returning a null-terminated snapshot. The property APIs intentionally signaling emptiness are also a compatibility signal that callers must treat ABI-8 property metadata as unavailable.
