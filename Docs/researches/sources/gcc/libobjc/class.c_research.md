# Research: sources/gcc/libobjc/class.c

## Purpose
Implements GNU Objective-C runtime class lookup, registration, dynamic class-pair allocation/disposal, class-link resolution, and basic class metadata accessors.

## Important APIs/Data Structures
Defines a 1024-bucket class hash table using `struct class_node`, `class_table_array`, and `__class_table_lock`. Public/runtime-facing functions include `objc_getClass`, `objc_lookUpClass`, `objc_getMetaClass`, `objc_getRequiredClass`, `objc_getClassList`, `objc_allocateClassPair`, `objc_registerClassPair`, `objc_disposeClassPair`, `objc_get_class`, `objc_get_meta_class`, `objc_lookup_class`, `__objc_update_classes_with_methods`, `__objc_resolve_class_links`, and metadata accessors like `class_getName`.

## Control Flow
Class registration inserts class objects into the hash, assigns class numbers, initializes unresolved class pairs, and later resolves superclass/subclass/meta-class links. Lookups are mostly lock-free reads over hash buckets, with optional unknown-class handlers. Dynamic class disposal unwinds ivars, methods, protocols, names, and paired meta-classes.

## Dependencies
Depends on many libobjc internal headers, runtime/global mutexes, selector and sparse-array helpers, and Objective-C ABI flags/macros such as `CLS_ISCLASS`.

## Integration Points
This file is central to message dispatch performance and dynamic class creation APIs used by compiler-generated or reflective Objective-C code.

## Risks
It mixes lock-free lookup assumptions with mutex-protected mutation and explicitly notes atomic pointer-assignment assumptions. Class-link resolution and dynamic disposal are structurally delicate and easy to break with ABI changes.

## Test/Build Signals
Build signal comes from inclusion in `libobjc/Makefile.in`'s `C_SOURCE_FILES`. No dedicated test file is listed here, so coverage is indirect through libobjc runtime use.
