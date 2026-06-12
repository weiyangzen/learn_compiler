# Research: sources/linux/drivers/infiniband/core/uverbs_ioctl.c

## Purpose

`uverbs_ioctl.c` implements the modern `RDMA_VERBS_IOCTL` entry point for userspace RDMA verbs. It translates an `ib_uverbs_ioctl_hdr` plus an array of `ib_uverbs_attr` descriptors into a validated `uverbs_attr_bundle`, invokes the selected method handler from the per-device `uverbs_api`, and commits or aborts uobject state when the call completes. The file also provides exported helpers used by method handlers to read flags and constants, copy structured output, build `ib_udata`, and validate driver-private user data.

## Important APIs and Data Structures

Key private structures are `bundle_priv`, which wraps a public `uverbs_attr_bundle` with allocation state, radix-tree lookup context, user attribute copies, and finalization bitmaps, and `bundle_alloc_head`, which tracks overflow allocations made during one syscall. `uapi_compute_bundle_size()` precomputes whether a method bundle fits on stack. `_uverbs_alloc()` is the per-bundle allocator used by `uverbs_alloc()` wrappers.

The main public entry is `ib_uverbs_ioctl()`. Supporting helpers include `uverbs_get_flags64()`, `uverbs_get_flags32()`, `uverbs_fill_udata()`, `uverbs_copy_to()`, `uverbs_output_written()`, `_uverbs_get_const_signed()`, `_uverbs_get_const_unsigned()`, `uverbs_copy_to_struct_or_zero()`, `uverbs_finalize_uobj_create()`, `_ib_copy_validate_udata_in()`, `_ib_copy_validate_udata_cm_fail()`, and `_ib_respond_udata()`.

## Control Flow

`ib_uverbs_ioctl()` rejects non-`RDMA_VERBS_IOCTL` commands, copies and checks the fixed header, validates `length` against `num_attrs`, rejects reserved fields, then enters the device disassociation SRCU read section. `ib_uverbs_cmd_verbs()` checks the driver id, looks up the object/method key in the API radix tree, allocates a bundle on stack or heap, initializes lookup shortcuts and bitmaps, and calls `ib_uverbs_run_method()`.

`ib_uverbs_run_method()` dereferences the handler under SRCU, copies the user attribute array, processes each attribute through `uverbs_set_attr()`, checks mandatory attributes with a bitmap subset test, builds driver `ib_udata` if the method has `UVERBS_ATTR_UHW`, and invokes the handler. Destroy methods call `uobj_destroy()` before the handler and `uobj_put_destroy()` afterward. `bundle_destroy()` finalizes all acquired uobjects and IDR arrays with either commit or abort semantics, then frees per-bundle overflow allocations.

## Dependencies

This file depends on `rdma/rdma_user_ioctl.h`, `rdma/uverbs_ioctl.h`, `rdma_core.h`, and `uverbs.h`. It relies on radix-tree APIs, SRCU, user-copy helpers, uobject helpers such as `uverbs_get_uobject_from_file()` and `uverbs_finalize_object()`, and the key encoding helpers defined around the uverbs API model.

## Integration Points

The dispatcher consumes the `uverbs_api` built in `uverbs_uapi.c` and called from the file operations in `uverbs_main.c`. All standard object handlers in the `uverbs_std_types_*.c` files are invoked through this path. The exported copy, const, flag, and `ib_udata` helpers are the common ABI surface used by provider-independent methods and low-level driver callbacks.

## Risks

The highest-risk areas are ABI validation and lifetime handling. Mandatory attributes, duplicate attributes, reserved fields, zero-trailing checks, and bounded flag masks protect forward compatibility. Uobject finalization must match the actual handler outcome; otherwise a failed create could leak hardware resources or a failed destroy could leave stale state. The radix shortcut in `uapi_get_attr_for_method()` must stay consistent with key layout. SRCU dereferencing is required because handlers may be nulled during device disassociation.

## Test and Build Signals

Useful signals include building `drivers/infiniband/core`, compiling with sparse/usercopy checks, and running rdma-core ioctl tests that exercise missing mandatory attributes, unsupported optional attributes, duplicate attributes, destroy failures, `UHW_IN/UHW_OUT`, and device removal during active calls. Runtime failures usually surface as `-EINVAL`, `-EOPNOTSUPP`, `-EPROTONOSUPPORT`, `-EIO`, or `-EFAULT` depending on where validation fails.
