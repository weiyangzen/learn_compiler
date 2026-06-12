# Research: sources/gcc/libobjc/objects.c

## Purpose
This file implements a small core of object lifecycle helpers for the GNU Objective-C runtime: instance allocation, raw object copying, disposal, class-name lookup, and dynamic class reassignment.

## Important APIs/Data Structures
- `class_createInstance(Class, size_t)` allocates zeroed storage for an instance plus optional trailing bytes.
- `object_copy(id, size_t)` performs a raw byte copy of an object into a fresh instance.
- `object_dispose(id)` frees object storage.
- `object_getClassName(id)` returns the class name or `"Nil"`.
- `object_setClass(id, Class)` swaps an object’s `class_pointer` and returns the old class.
- The implementation relies on runtime class metadata fields such as `class->instance_size`, `class->gc_object_type`, and `object->class_pointer`.

## Control Flow
- `class_createInstance`:
  - checks `CLS_ISCLASS(class)`
  - allocates via `GC_malloc_explicitly_typed` when `OBJC_WITH_GC`, otherwise `objc_calloc`
  - initializes `new->class_pointer`
  - leaves C++ constructor support as TODO
- `object_copy`:
  - validates non-nil object and class-like `class_pointer`
  - allocates a new instance with identical class and `extraBytes`
  - copies `instance_size + extraBytes` bytes using `memcpy`
- `object_dispose`:
  - validates the object/class pointer
  - frees storage with `objc_free`
  - always returns `nil`
- `object_getClassName` returns class name directly from `class_pointer` or `"Nil"` for nil.
- `object_setClass` returns `Nil` for nil objects; otherwise swaps class pointers in place.

## Dependencies
- Includes:
  - `objc/runtime.h` for public declarations and memory helpers
  - `objc/thr.h` because private runtime headers require it
  - `objc-private/module-abi-8.h` for `CLS_ISCLASS`
  - `objc-private/runtime.h` for runtime internals
  - `<string.h>` for `memcpy`
- Optionally integrates with Boehm GC headers under `OBJC_WITH_GC`.

## Integration Points
- Called by higher-level runtime APIs and user code needing dynamic allocation or legacy object operations.
- Depends on runtime class layout established elsewhere, especially correct `instance_size` and class validity bits.
- GC-aware builds change allocator behavior without changing API signatures.

## Risks
- `object_copy` is a shallow memory copy; it does not run constructors, adjust interior ownership, or perform semantic cloning.
- `object_dispose` does not run destructors; comments explicitly mark C++ destruction as unimplemented.
- `object_setClass` is documented in the public header as not really thread-safe, and this implementation simply writes `class_pointer`.
- `extraBytes` semantics are called out as unclear, so callers can easily mismatch create/copy expectations.

## Test/Build Signals
- Compile-time branch on `OBJC_WITH_GC` means builds should exercise GC and non-GC allocation paths.
- Comments flag unimplemented constructor/destructor semantics, so tests should focus on raw storage behavior rather than language-level object lifetime guarantees.
