# Research: sources/linux/include/linux/greybus.h

## Purpose
This top-level Greybus kernel header aggregates Greybus subsystem interfaces and declares the Greybus driver/bus registration API.

## Important APIs/Data Structures
`struct greybus_driver` contains a driver name, bundle probe/disconnect callbacks, bundle ID table, and embedded `device_driver`. Match macros build `greybus_bundle_id` entries by vendor/product or class. Constants define Greybus protocol version and CPort limits. Helpers get/set bundle driver data and validate CPort IDs.

## Control Flow
A Greybus function driver declares an ID table and registers with `greybus_register()` or `module_greybus_driver()`. The Greybus bus matches bundles to drivers, calls probe, and later calls disconnect. Debugfs and bus/device type symbols are initialized elsewhere.

## Dependencies
This header is kernel-only and includes device, module, runtime PM, IDR, and all Greybus subheaders for IDs, manifests, host devices, SVC, control, modules, interfaces, bundles, connections, and operations.

## Integration Points
Protocol drivers include this header to bind to Greybus bundles. Core Greybus code exports bus type, device types, debugfs root, and global disable state.

## Risks
CPort IDs must be checked against both `CPORT_ID_BAD` and host `num_cports`. Driver data is attached to bundle devices, so disconnect paths must clear or stop users before device teardown.

## Test/Build Signals
Build signals include `__KERNEL__` users and Greybus core symbols. Runtime signals include driver match/probe by class or vendor/product, module registration/unregistration, debugfs availability, and correct behavior when Greybus is disabled.
