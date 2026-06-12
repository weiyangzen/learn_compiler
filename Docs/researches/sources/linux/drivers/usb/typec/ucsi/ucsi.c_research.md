# Research: sources/linux/drivers/usb/typec/ucsi/ucsi.c

## Purpose
This file implements the UCSI core. It provides the common command engine, PPM reset and notification handling, connector registration, Type-C role swap operations, partner/cable/plug/altmode discovery, USB PD capability registration, power-supply updates, resume handling, debugfs lifecycle, and exported APIs used by UCSI transport drivers.

## Important APIs and Data Structures
Key exported functions are `ucsi_create()`, `ucsi_destroy()`, `ucsi_register()`, `ucsi_unregister()`, `ucsi_notify_common()`, `ucsi_sync_control_common()`, `ucsi_send_command()`, `ucsi_connector_change()`, `ucsi_resume()`, `ucsi_get_drvdata()`, `ucsi_set_drvdata()`, and connector mutex helpers.

The important state objects are `struct ucsi`, `struct ucsi_connector`, and internal `struct ucsi_work` retry tasks. `struct ucsi_operations`, defined in `ucsi.h`, abstracts transport I/O and optional quirks. Connector state caches UCSI capability/status bitmaps, Type-C objects, altmode arrays, power-supply state, PDOs, USB PD objects, role switch, and identities.

## Control Flow
Transport drivers create a `struct ucsi`, set private data, and call `ucsi_register()`. Registration reads UCSI version, schedules asynchronous `ucsi_init()`, and registers debugfs. Initialization resets the PPM, enables minimal notifications, reads capabilities, allocates connectors, registers each Type-C port, then enables all supported notifications and handles any pending CCI connector event.

Command flow is serialized by `ppm_lock`. `ucsi_run_command()` calls the transport sync operation, handles busy by cancelling, requires command complete, maps not-supported/error bits, and ACKs command and optional connector change. Errors can be expanded through `GET_ERROR_STATUS`. `ucsi_notify_common()` is called by transports when CCI changes and completes pending command/ACK completions or schedules connector work.

Connector change work reads connector status with connection ACK, traces it, applies transport status hooks, updates power/data roles, orientation, power opmode, partner/cable/plug objects, PDOs, PD identities, altmodes, USB roles, and cached UCSI 2.1 power readings. Partner tasks retry delayed operations that commonly fail while firmware is still settling.

## Dependencies
The file depends on Type-C class APIs, Type-C DP/TBT helper registration, USB role switch, USB PD capability APIs, power-supply helper stubs or implementations, debugfs helper stubs or implementation, workqueues, completions, mutexes, and the transport-supplied `ucsi_operations`.

## Integration Points
Transport front-ends implement `ucsi_operations` in files such as `ucsi_acpi.c`, `ucsi_ccg.c`, and `cros_ec_ucsi.c`. Optional helpers integrate through `ucsi_register_displayport()`, `ucsi_register_thunderbolt()`, and `ucsi_register_port_psy()`. Type-C userspace sees registered ports, partners, cables, plugs, altmodes, PD capabilities, and role-swap operations.

## Risks
The core is heavily asynchronous. Races around connector disconnect, altmode work, partner retry tasks, and unregister are central risks. Version-aware bitfields must be used correctly, especially across UCSI 1.x, 2.x, and 3.0. PPM reset and role-swap timeout recovery can disrupt live connections. Error cleanup must unregister Type-C and USB PD objects in the reverse order they were registered.

## Test and Build Signals
Build signals include successful `typec_ucsi` builds with optional debugfs, tracing, power-supply, DP, and TBT combinations. Runtime signals include UCSI version logs, registered Type-C ports, connector trace events, role swap success/failure behavior, power-supply notifications, altmode registration, PDO/identity discovery, and correct suspend/resume notification restoration.
