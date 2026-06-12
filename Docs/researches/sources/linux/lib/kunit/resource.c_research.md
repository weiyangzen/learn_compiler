# Research: sources/linux/lib/kunit/resource.c

## Purpose
This file implements KUnit managed resources and deferred actions, giving tests a common way to tie allocations and cleanup callbacks to test lifetime.

## Important APIs/Data Structures
- `__kunit_add_resource()` initializes a `struct kunit_resource`, optional init callback, free callback, refcount, and insertion into `test->resources`.
- `kunit_remove_resource()` and `kunit_destroy_resource()` unlink resources and drop list/find references.
- `struct kunit_action_ctx` wraps an action callback and context inside a KUnit resource.
- `kunit_add_action()`, `kunit_add_action_or_reset()`, `kunit_remove_action()`, and `kunit_release_action()` implement deferred cleanup callbacks.

## Control Flow
- Resource addition initializes the resource, then appends it to the test resource list under `test->lock`.
- Removal deletes the list node under the same lock and drops the list-held reference if it was linked.
- Destroy finds a matching resource, removes it, then drops the find reference.
- Action release finds the matching action resource and either suppresses the callback (`remove_action`) or removes it so its free path invokes the callback (`release_action`).

## Dependencies
- Depends on `<kunit/resource.h>`, `<kunit/test.h>`, kref reference counting, spinlocks, lists, and slab allocation.
- Relies on `kunit_find_resource()` and `kunit_put_resource()` declared outside this file.

## Integration Points
- Core lifetime service for many KUnit helpers, including string streams, platform devices, user mappings, static stubs, and generic `kunit_kmalloc` cleanup.
- The action API lets helper code express cleanup without defining a custom resource type.

## Risks
- Every resource has multiple reference owners; missing a `kunit_put_resource()` can leak, while an extra put can run cleanup too early.
- Action matching requires both function and context to match, so reused contexts or wrappers must be consistent.
- The code assumes resource list mutations are protected by `test->lock`; callers bypassing the API risk corrupting cleanup order.

## Test/Build Signals
- Build signal: KUnit core and helper modules link exported resource/action symbols.
- Runtime signal: `kunit-test.c` resource and action suites validate allocation, removal, release, and cleanup ordering.
