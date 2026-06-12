# Research: sources/linux/drivers/infiniband/core/uverbs_uapi.c

## Purpose

`uverbs_uapi.c` builds, finalizes, disables, and destroys the per-device uverbs API description. It merges the core object/method/attribute definitions with optional driver definitions into a radix tree, derives fast legacy write-command lookup arrays, removes unsupported API portions, and sanitizes driver-owned pointers during disassociation.

## Important APIs and Data Structures

Important public APIs are `uverbs_alloc_api()`, `uverbs_destroy_api()`, `uverbs_disassociate_api_pre()`, and `uverbs_disassociate_api()`. Key internal helpers include `uapi_add_elm()`, `uapi_add_get_elm()`, `uapi_create_write()`, `uapi_merge_method()`, `uapi_merge_obj_tree()`, `uapi_disable_elm()`, `uapi_merge_def()`, `uapi_finalize_ioctl_method()`, `uapi_finalize()`, `uapi_finalize_disable()`, `uapi_remove_object()`, and `uapi_remove_method()`.

Central structures are `uverbs_api`, `uverbs_api_object`, `uverbs_api_ioctl_method`, `uverbs_api_write_method`, `uverbs_api_attr`, and `uapi_definition`. The radix-tree key space encodes objects, ioctl methods, legacy write methods, extended write methods, and attributes.

## Control Flow

`uverbs_alloc_api()` allocates an API, initializes its radix tree and driver id, merges `uverbs_core_api`, merges `ibdev->driver_def`, removes unsupported definitions, finalizes lookup metadata, and returns the result. On validation errors it destroys the partial API and reports non-memory failures.

`uapi_merge_def()` interprets definition entries. Chain entries recurse, object-tree entries merge declared object trees, support predicates disable the current object or method when provider callbacks are missing, object-start entries establish scope, and write entries create legacy write methods. `uapi_merge_method()` creates ioctl method entries and inserts immutable attribute specs. `uapi_merge_obj_tree()` records object type attributes and merges each method.

`uapi_finalize_disable()` repeatedly scans the radix tree, removing disabled objects, methods, write methods, and methods whose mandatory object attributes refer to missing disabled objects. `uapi_finalize_ioctl_method()` builds mandatory-attribute bitmaps, detects `UHW`, records destroy attribute bkeys, enforces only one NEW or DESTROY uobject per method, computes bitmap length, and calls `uapi_compute_bundle_size()`. `uapi_finalize()` creates dense write and write_ex arrays filled with a not-supported method and overlays real methods from the radix tree.

During disassociation, `uverbs_disassociate_api_pre()` nulls `ib_dev`, removes driver method handlers by assigning NULL under RCU, and waits for SRCU readers. `uverbs_disassociate_api()` then clears driver-owned object type attributes and enum tables.

## Dependencies

The file depends on `rdma/uverbs_ioctl.h`, `rdma/rdma_user_ioctl.h`, Linux bit operations and radix trees, `rdma_core.h`, and `uverbs.h`. It references all core `uverbs_def_obj_*` arrays and the legacy `uverbs_def_write_intf`.

## Integration Points

The API built here is stored in `ib_uverbs_device` by `uverbs_main.c` and consumed by `uverbs_ioctl.c` and legacy write dispatch. Standard object files contribute their method trees through `uverbs_core_api`; providers can extend the API through `ib_device.driver_def`.

## Risks

The merge and disable logic is foundational. Bad key construction, duplicate attributes, driver attempts to mutate core attributes, or multiple NEW/DESTROY uobjects in one method can break ioctl finalization. Support gating must remove whole methods when mandatory object dependencies are unavailable. Disassociation safety depends on nulling driver callbacks and driver-owned data before module memory can disappear.

## Test and Build Signals

Build signals include all object definition arrays being visible and key helper macros compiling. Runtime tests should instantiate devices with different provider callback sets, verify unsupported methods are absent or return not-supported, exercise driver extension definitions, inspect legacy write lookup behavior, and remove devices while ioctl calls are in flight.
