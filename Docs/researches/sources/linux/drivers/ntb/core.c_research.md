# Research: sources/linux/drivers/ntb/core.c

## Purpose
This file implements the NTB bus framework. It lets NTB hardware drivers register `struct ntb_dev` devices and lets NTB clients register `struct ntb_client` drivers, then dispatches probe/remove and link/doorbell/message events through the NTB context callback interface.

## Important APIs/Data Structures
The exported APIs are `__ntb_register_client()`, `ntb_unregister_client()`, `ntb_register_device()`, `ntb_unregister_device()`, `ntb_set_ctx()`, `ntb_clear_ctx()`, `ntb_link_event()`, `ntb_db_event()`, `ntb_msg_event()`, and default port helper functions. The core uses `struct bus_type ntb_bus`, `struct ntb_dev`, `struct ntb_client`, and `struct ntb_ctx_ops`.

## Control Flow
Module init registers the `ntb` bus. Client registration validates client ops, fills a `device_driver` bound to the NTB bus, and calls `driver_register()`. Device registration validates the PCI device and NTB ops, initializes release completion and context lock, sets the device parent/name/release callback, and calls `device_register()`.

When the driver core matches an NTB client to an NTB device, `ntb_probe()` gets a device reference and calls the client's probe. On failure it drops the reference; `ntb_remove()` calls client remove and drops the reference. `ntb_unregister_device()` unregisters and waits for the release completion.

Event functions take `ctx_lock` with IRQ-save semantics and call the active context callbacks if present. Default port helpers map simple primary/secondary topologies to standard NTB port IDs.

## Dependencies
This file depends on the Linux driver model, PCI, modules, and public NTB API declarations in `<linux/ntb.h>`.

## Integration Points
Hardware drivers call `ntb_register_device()` and `ntb_unregister_device()`. Client drivers call the NTB client registration wrappers and set their per-device context with `ntb_set_ctx()`. Hardware interrupt handlers call `ntb_link_event()`, `ntb_db_event()`, or `ntb_msg_event()` to notify clients.

## Risks
Context callbacks execute under a spinlock, so clients must keep callbacks IRQ-safe and non-sleeping. `ntb_set_ctx()` rejects replacement when a context is already installed, so clients must clear before resetting. Device lifetime relies on matching the extra reference taken in probe with `put_device()` in remove or probe failure.

## Test/Build Signals
Build requires `CONFIG_NTB`. Runtime validation includes registering a dummy hardware device and client, verifying probe/remove ordering, testing context set/clear error paths, firing link/doorbell/message events, and unloading hardware/client modules in different orders.
