# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_internal.h

## Purpose

This header declares creation helpers for i915 internal GEM objects. It separates the public default internal-object creator from the lower-level variant that accepts custom object operations.

## Important APIs and Data Structures

The exported declarations are `i915_gem_object_create_internal()` and `__i915_gem_object_create_internal()`. They return `struct drm_i915_gem_object *` or an error pointer. The lower-level function accepts `const struct drm_i915_gem_object_ops *` so specialized internal backends can reuse the common private-object initialization path.

## Control Flow

There is no executable control flow in this header. It defines an include guard, includes Linux fixed-width type support through `<linux/types.h>`, and forward-declares the object, ops, and device-private types used by the prototypes.

## Dependencies

The header intentionally avoids including the full object type. Implementations and callers that dereference object internals must include `i915_gem_object.h` or related definitions separately.

## Integration Points

Subsystems needing private kernel GEM storage include this header to create volatile internal objects. Custom internal object implementations can call the underscored helper with specialized `drm_i915_gem_object_ops`.

## Risks

The API returns error pointers, so callers must use `IS_ERR()`/`PTR_ERR()` conventions. The created objects are internal and volatile by implementation contract; exposing them to userspace or relying on unpinned contents would be incorrect.

## Test and Build Signals

Compile coverage verifies the prototypes and type visibility. Runtime coverage is indirect through tests for ring buffers, context backing data, or other internal users that allocate and pin internal GEM objects.
