# Research: sources/linux/include/kunit/resource.h

## Purpose
This header defines KUnit's test-managed resource API. It lets tests register allocations, handles, and arbitrary cleanup actions that are released automatically when a test exits, including assertion-abort paths.

## Important APIs/Data Structures
The core object is `struct kunit_resource`, with user data, optional name, cleanup callback, refcount, list node, and ownership flag. Public entry points include `kunit_add_resource()`, `kunit_add_named_resource()`, `kunit_alloc_resource()`, `kunit_alloc_and_get_resource()`, `kunit_find_resource()`, `kunit_destroy_resource()`, `kunit_remove_resource()`, and action helpers such as `kunit_add_action_or_reset()` and `kunit_release_action()`.

## Control Flow
Resources are inserted through `__kunit_add_resource()`, then held by the test's resource list. Lookup walks the list under `test->lock`, increments the resource refcount, and requires `kunit_put_resource()`. Removal detaches the resource; final free happens when the refcount reaches zero and `kunit_release_resource()` invokes the resource-specific cleanup.

## Dependencies
The header depends on `kunit/test.h`, Linux `kref`, list, slab, spinlock, and string/error conventions.

## Integration Points
It is included by broader KUnit APIs and resource wrappers such as skb helpers. It mirrors devres-style deferred cleanup for unit tests.

## Risks
The biggest risks are mismatched get/put ownership, duplicate named resources, wrong GFP flags for context, and direct function-pointer casts that bypass `KUNIT_DEFINE_ACTION_WRAPPER()` CFI guidance.

## Test/Build Signals
Build coverage comes from KUnit-enabled configurations. Runtime signals are leaked resources, missing deferred cleanup, duplicate-name `-EEXIST`, and failure-path tests that verify cleanup after aborted assertions.
