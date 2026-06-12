# Research: sources/gcc/libobjc/methods.c

## Purpose
`methods.c` implements a subset of Objective-C method reflection and method-swizzling helpers for ABI-8. It lets callers inspect method metadata, copy flattened method lists, and replace or exchange implementations while keeping dispatch tables coherent.

## Important APIs/Data Structures
The file exports `method_getName`, `method_getTypeEncoding`, `method_getImplementation`, `method_getDescription`, `class_copyMethodList`, `method_setImplementation`, and `method_exchangeImplementations`. It operates on `struct objc_method` and the linked-list container `struct objc_method_list` from `module-abi-8.h`.

## Control Flow
Simple getters return fields directly when the method pointer is non-null. `class_copyMethodList` takes `__objc_runtime_mutex`, counts methods across the linked list, allocates a flat null-terminated array, and copies pointers into it. Mutation APIs also take `__objc_runtime_mutex`, patch the `method_imp` slots, and then call `__objc_update_classes_with_methods` so dispatch tables using those methods are refreshed.

## Dependencies
This implementation depends on runtime metadata definitions in `objc-private/module-abi-8.h`, the global runtime mutex and updater declaration from `objc-private/runtime.h`, and allocation from the C library. It also includes `objc/thr.h` because synchronization primitives back the runtime mutex.

## Integration Points
The method metadata consumed here is populated during module loading in `init.c`, while dispatch-table refresh hooks are part of the runtime internals declared in `objc-private/runtime.h`. Public callers reach these functions through `objc/runtime.h` conventions even though the listed public headers in this task only show the lower-level message APIs.

## Risks
Method mutation is only serialized by the runtime mutex; callers racing with message sends rely on the downstream dispatch-table update path being correct. `class_copyMethodList` returns internal method pointers rather than copies of the method records, so callers must treat them as runtime-owned objects whose lifetime and mutability are shared.

## Test/Build Signals
Successful behavior means copied method arrays reflect all linked method lists and swizzled methods immediately affect later dispatch through refreshed tables. Deadlocks, stale IMPs after `method_setImplementation`, or partially exchanged methods would all indicate integration problems with the runtime update path.
