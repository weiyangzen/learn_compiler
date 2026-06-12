# Research: sources/linux/net/devlink/devl_internal.h

## Purpose
`devl_internal.h` defines the internal devlink core structures, shared helpers, lock assertions, netlink dump state, notification helpers, and cross-file function declarations used by the devlink implementation files.

## Important APIs/Data Structures
The internal `struct devlink` contains the global index, object collections for ports/rates/shared buffers/dpipe/resources/params/regions/reporters/traps/linecards, ops pointer, snapshot IDs, reload stats, parent device/driver, namespace, instance mutex, refcount, RCU release work, nested relationship state, and aligned private storage.

`struct devlink_dev_stats` stores local and remote reload counters. `struct devlink_nl_dump_state` stores per-dump iteration state shared by multiple dump handlers. `struct devlink_obj_desc` carries notification filter keys for device and optional port identity.

Important inline helpers include registration assertions, `devlinks_xa_for_each_registered_get`, `devl_is_registered()`, `devl_dev_lock()`, `devl_dev_unlock()`, `devlink_nl_put_handle()`, `devlink_nl_put_u64()`, notification send wrappers, and object-desc initialization helpers.

## Control Flow
The header establishes the shared locking contract: before registration, drivers are in initialization context; after registration, userspace and driver access must serialize through the devlink instance lock. Netlink pre/post handlers use the declared lookup helpers and `devl_dev_lock()` wrappers to pair optional device locking with devlink locking.

Notification helpers check listener presence, initialize descriptors, and send multicast messages through the generic netlink family with optional socket-level filtering. Dump helpers store state in `netlink_callback->ctx` after asserting the context fits.

## Dependencies
The header depends on device, ethernet, mutex, netdevice, notifier, workqueue, xarray, public `net/devlink.h`, network namespace, rtnetlink, RDMA verbs declarations, and generated `netlink_gen.h`.

## Integration Points
Every devlink feature file in this subset includes this header. `core.c` owns the `struct devlink` lifecycle, `netlink.c` owns the `devlink_nl_family`, and feature files use the lists/xarrays and helper declarations to implement their command handlers. Generated netlink operation tables reference the pre/post/doit/dump functions declared here.

## Risks
Because this header exposes internal layout across many files, field changes require coordinated updates across all devlink objects. Locking helper misuse can create deadlocks with device locks or unsafely expose unregistered instances. Dump-state union fields are shared between command families, so each dump handler must reset or interpret the correct fields.

## Test/Build Signals
Build validation should catch declaration drift between this header, generated netlink code, and implementation files. Runtime signals include lockdep coverage for `devl_assert_locked()`, notification filtering tests, and dump iteration tests that exercise `devlink_nl_dump_state`.
