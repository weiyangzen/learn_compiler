# Research: sources/linux/drivers/greybus/core.c

## Purpose

This file is the Greybus core bus driver. It registers the `greybus` bus type, matches Greybus bundle devices to Greybus protocol drivers, manages probe/remove runtime-PM setup for bundles, exposes driver registration helpers, and sequences Greybus core initialization and teardown.

## Important APIs/Data Structures

- `greybus_bus_type` defines the bus callbacks: `.match`, `.uevent`, `.probe`, `.remove`, and `.shutdown`.
- `greybus_register_driver()` and `greybus_deregister_driver()` are exported registration wrappers for `struct greybus_driver`.
- `greybus_disabled()` exposes the `nogreybus` boot/module parameter gate.
- `greybus_match_id()` and `greybus_match_one_id()` evaluate `struct greybus_bundle_id` tables against `struct gb_bundle` vendor, product, and class fields.
- The device-type helpers distinguish host devices, modules, interfaces, controls, bundles, and SVC devices before uevent and shutdown handling.

## Control Flow

`gb_init()` exits early when Greybus is disabled, creates the debugfs root, registers the bus, initializes host-device ID state with `gb_hd_init()`, and initializes operation caches/workqueue via `gb_operation_init()`. Failure paths unwind in reverse order.

Driver binding starts in `greybus_match_device()`, which only matches `greybus_bundle_type` devices. `greybus_probe()` confirms a matching ID, resumes the parent interface, activates the bundle through the control protocol, enables runtime PM for the bundle device, and calls the protocol driver's `probe()`. On failure it warns about leaked connections, deactivates the bundle, and unwinds runtime PM.

`greybus_remove()` resumes the bundle, disables receive or forcibly disables non-offloaded connections depending on interface disconnect state, calls driver `disconnect()`, checks that connections were destroyed, deactivates the bundle if possible, and disables runtime PM.

`gb_exit()` tears down operations, host-device globals, the bus, debugfs, and synchronizes tracepoint unregistering.

## Dependencies

This file depends on the Linux driver core, runtime PM, module/core parameters, uevent helpers, and Greybus types declared in `<linux/greybus.h>`. It calls into Greybus debugfs, host-device, operation, control, bundle, and connection helpers implemented in sibling Greybus files.

## Integration Points

Transport drivers call `gb_hd_create()` and `gb_hd_add()` after `gb_init()` has registered the bus. Greybus protocol drivers bind through `greybus_register_driver()`. Userspace sees Greybus topology metadata through uevents containing bus, module, interface, Greybus ID, bundle, and bundle class values.

## Risks

Runtime-PM usage is central: incorrect get/put or autosuspend transitions can strand interfaces active or suspended during driver probe/remove. Probe assumes protocol drivers destroy their own connections on failure and disconnect, so leaks are only warned about. The `nogreybus` gate makes all registration fail with `-ENODEV`, which can look like missing hardware if boot parameters are overlooked.

## Test/Build Signals

Build signals include successful compilation of the Greybus core module and tracepoint generation due to `CREATE_TRACE_POINTS`. Runtime signals include `/sys/bus/greybus`, successful Greybus driver registration logs, bundle uevents with expected variables, and debugfs root creation. Removal tests should verify that protocol drivers leave `bundle->connections` empty and that interface runtime PM balances cleanly.
