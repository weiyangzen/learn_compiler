# Research: sources/linux/drivers/dpll/dpll_core.c

## Purpose
- Implements the in-kernel DPLL subsystem object model: device and pin allocation, registration, cross-linking, notifier emission, ownership tracking, and netlink-family bring-up.
- Provides the core exported helpers that vendor DPLL drivers use to create persistent `dpll_device`/`dpll_pin` objects and expose them to user space.

## Important APIs/Data Structures
- Global synchronization and storage are centered on `dpll_lock`, `dpll_device_xa`, and `dpll_pin_xa`, with `DPLL_REGISTERED` marks used to distinguish allocated objects from user-visible registered ones.
- `struct dpll_device_registration` and `struct dpll_pin_registration` bind subsystem objects to owner ops tables, private data, cookies, and optional ref-tracker state.
- `struct dpll_pin_ref` is the generic link object used in xarrays to represent pin-to-DPLL, pin-to-parent-pin, or DPLL-to-pin relationships while also carrying a registration list and refcount.
- Core exported APIs include `dpll_device_get()/put()`, `dpll_device_register()/unregister()`, `dpll_pin_get()/put()`, `dpll_pin_register()/unregister()`, `dpll_pin_on_pin_register()/unregister()`, `dpll_pin_ref_sync_pair_add()`, `dpll_pin_fwnode_set()`, `fwnode_dpll_pin_find()`, notifier registration helpers, and private-data accessors such as `dpll_priv()`.
- Internal helpers like `dpll_xa_ref_pin_add()/del()` and `dpll_xa_ref_dpll_add()/del()` maintain bidirectional references while taking and releasing object refcounts.

## Control Flow
- Module initialization in `dpll_init()` registers the generic netlink family `dpll_nl_family`; module exit unregisters it and destroys the subsystem mutex.
- `dpll_device_get()` and `dpll_pin_get()` are factory-or-lookup entry points. Under `dpll_lock` they scan the global xarrays for an existing object keyed by `(clock_id, idx, module)` and otherwise allocate a new object with xarray ID assignment, refcount initialization, nested xarrays, and optional ref-tracker setup.
- `dpll_device_register()` validates required ops, creates a `dpll_device_registration`, stores owner-private data, increments the device refcount, and on first registration marks the device as registered and emits a create notification.
- `dpll_device_unregister()` sends a delete notification, removes the matching registration, drops the registration-held refcount, and clears the registered mark when the last owner goes away.
- Pin registration is two-way. `__dpll_pin_register()` adds the pin to the DPLL’s `pin_refs`, adds the DPLL to the pin’s `dpll_refs`, marks the pin registered, and emits create notifications. `dpll_pin_register()` adds validation for required pin ops and module/clock identity matching before calling that helper.
- Parent/child topology goes through `dpll_pin_on_pin_register()`, which records the parent in `pin->parent_refs`, then registers the child pin on every DPLL already connected to the parent. On failure it unwinds partial registrations across those DPLLs.
- `dpll_pin_unregister()` and `dpll_pin_on_pin_unregister()` remove cross-links, clear ref-sync relationships, emit delete notifications, and clear the pin’s registered mark once no DPLL references remain.
- Object destruction is deferred until refcounts drop to zero in `__dpll_device_put()` and `__dpll_pin_put()`. Those paths remove the object from global xarrays, free nested xarrays and copied properties, release firmware-node references, return dynamic pin indexes to the IDA, shut down ref-tracker directories, and finally free memory (`kfree_rcu()` for pins).
- Notification flow is centralized in `dpll_device_notify()`, `dpll_pin_notify()`, and `call_dpll_notifiers()`, all of which require `dpll_lock` and emit raw-notifier events plus netlink-facing create/change/delete notifications through helpers declared elsewhere.

## Dependencies
- Depends on kernel xarray, IDA, refcount, notifier, device-property, firmware-node, RCU, and slab APIs.
- Includes `dpll_core.h` for shared object definitions and `dpll_netlink.h` for notification and generic-netlink integration.
- Optional reference tracking is compiled in under `CONFIG_DPLL_REFCNT_TRACKER` and depends on the ref-tracker subsystem selected by Kconfig.

## Integration Points
- Exported GPL symbols make this file the central service layer for vendor DPLL drivers under `drivers/dpll/`.
- `dpll_nl_family` registration ties the core object graph to the userspace netlink ABI implemented by the other DPLL source files.
- `dpll_netdev_pin_set()` and `dpll_netdev_pin_clear()` bridge DPLL pin objects into `struct net_device` for network-stack-facing devices.
- Firmware-node association through `dpll_pin_fwnode_set()` and `fwnode_dpll_pin_find()` lets board description or device discovery map external topology objects back to DPLL pins.

## Risks
- The code maintains several overlapping ownership graphs: global xarrays, per-device pin refs, per-pin DPLL refs, parent-pin refs, and ref-sync refs. Any missing add/remove symmetry can leak objects or free them while still reachable.
- Registration and visibility are decoupled from allocation; objects can exist in global xarrays before the `DPLL_REGISTERED` mark is set. Callers that bypass the intended helpers could observe partially initialized state.
- Parent-pin registration fans a child pin out across all DPLLs attached to the parent, so failure unwinding is nontrivial and easy to regress.
- The subsystem relies on a single global mutex for most operations. That keeps invariants simple but makes notifier behavior and lock ordering important.
- Property duplication and dynamic pin-index allocation add extra failure points during pin creation, especially for user-specified frequency arrays and label strings.

## Test/Build Signals
- Build signals: successful linkage of the DPLL core with the generic netlink family and exported-symbol surface.
- Runtime signals include warnings from `ASSERT_DPLL_*` and `WARN_ON()` validation checks, netlink-family registration success, and optional ref-tracker debugfs output when `CONFIG_DPLL_REFCNT_TRACKER` is enabled.
- Good regression coverage includes repeated get/register/unregister/put cycles, parent-pin topology creation and teardown, firmware-node lookup, notifier subscription behavior, and leak detection with refcount tracking enabled.
