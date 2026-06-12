# Research: sources/linux/drivers/media/v4l2-core/v4l2-ctrls-core.c

## Purpose

This file is the implementation core of the V4L2 control framework. It owns control handler initialization/freeing, control creation, reference indexing, type operations, value storage transitions, validation for standard scalar and compound controls, clustering/autoclustering, event emission, handler setup, and firmware-node property controls.

## Important APIs/Data Structures

- `struct v4l2_ctrl_handler`, `struct v4l2_ctrl`, and `struct v4l2_ctrl_ref` are manipulated here through handler lists, hash buckets, sorted refs, and per-control current/new/default/min/max storage.
- Standard type operations are collected in `std_type_ops`: equality, initialization, min/max initialization, logging, and validation.
- Exported type helpers include `v4l2_ctrl_type_op_equal()`, `v4l2_ctrl_type_op_init()`, `v4l2_ctrl_type_op_log()`, and `v4l2_ctrl_type_op_validate()`.
- Value transition helpers include `cur_to_new()`, `new_to_cur()`, `new_to_req()`, `cur_to_req()`, and `req_to_new()`.
- Handler/ref APIs include `v4l2_ctrl_handler_init_class()`, `v4l2_ctrl_handler_free()`, `find_ref()`, `find_ref_lock()`, `v4l2_ctrl_find()`, and `handler_new_ref()`.
- Constructor APIs include `v4l2_ctrl_new_custom()`, `v4l2_ctrl_new_std()`, `v4l2_ctrl_new_std_menu()`, `v4l2_ctrl_new_std_menu_items()`, `v4l2_ctrl_new_std_compound()`, and `v4l2_ctrl_new_int_menu()`.
- Cluster APIs include `v4l2_ctrl_cluster()`, `v4l2_ctrl_auto_cluster()`, `update_from_auto_cluster()`, and `try_or_set_cluster()`.

## Control Flow

Handler initialization sets up the lock, control/ref lists, hash buckets, cached lookup pointer, and request-specific fields. Control creation normalizes type metadata from definitions, validates range/menu constraints, computes element size and array dimensions, allocates current/new storage, initializes defaults through type ops, creates a handler ref, and links owned controls into the handler.

Lookups use a fast path through `hdl->cached`, otherwise a bucket chain keyed by control ID. The sorted `ctrl_refs` list supports ordered traversal and duplicate suppression. Adding refs can also auto-create class controls and can optionally allocate per-request value storage.

Validation is type-specific. Scalar controls are clamped, rounded, masked, or range-checked. String controls are length and step checked. Compound controls have detailed validation and normalization for MPEG2, H.264, VP8, VP9, HEVC, AV1, FWHT, HDR10, area, and rectangle structures, including zeroing padding/reserved fields so equality comparisons by `memcmp` are stable.

The set path centers on `try_or_set_cluster()`. It fills missing cluster values from current state, checks grabbed controls, calls driver `try_ctrl`, detects real changes, calls driver `s_ctrl` for a set, updates auto/manual cluster flags, copies new values to current values, sends events, and calls optional notification callbacks.

## Dependencies

The file depends on V4L2 public control/event/fwnode headers and the private header `v4l2-ctrls-priv.h`. It invokes driver control operations through `call_op()`, uses kernel allocation helpers (`kzalloc`, `kvzalloc`, `kvmalloc`), mutex/list/hash primitives, and V4L2 event queueing. Codec validation depends on many UAPI structures and constants from V4L2 controls headers.

## Integration Points

- `v4l2-ctrls-api.c` uses this file for query, get, try, set, event, and driver-helper operations.
- `v4l2-ctrls-request.c` uses request value helpers and handler cloning for media request integration.
- `v4l2-ctrls-defs.c` supplies names, standard menu tables, type/range/default metadata, and flags used by standard constructors.
- Drivers create controls through exported constructors, set up clusters, provide `v4l2_ctrl_ops`, and often call `v4l2_ctrl_handler_setup()` during probe or stream setup.
- Event subscribers receive changes through `send_event()` and `send_initial_event()` when values, flags, ranges, or dimensions change.

## Risks

This is shared infrastructure with a wide blast radius. Incorrect validation can either reject valid codec controls or allow malformed stateless codec metadata into drivers. Dynamic array and request value allocation paths can fail under memory pressure and must preserve old state. The code relies heavily on correct lock ownership: several exports assert that the handler lock is held, while API wrappers lock around cluster masters. Autocluster transitions are subtle because switching from auto to manual can require capturing volatile values first. Equality for compound controls uses raw memory, so padding/reserved zeroing is essential.

## Test/Build Signals

Build signals include compiling drivers that instantiate every standard scalar, menu, string, array, dynamic-array, and stateless codec compound control type. Runtime tests should cover handler init/free, duplicate controls, handler merging, class auto-creation, standard/custom constructors, range modification, dimension modification, clustered and autoclustered controls, volatile controls, event notification, request value copying, and firmware-node orientation/rotation controls. `v4l2-compliance` plus stateless codec driver tests are the most relevant behavioral signals.
