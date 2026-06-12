# Research: sources/linux/drivers/platform/surface/surface_acpi_notify.c

## Purpose

This file implements the Surface ACPI Notify (SAN) shim. It translates ACPI GenericSerialBus OperationRegion requests into synchronous SSAM requests, relays SSAM battery and thermal events back into ACPI `_DSM` notifications, and exposes a notifier chain for discrete GPU events sent through ACPI.

## Important APIs/Data Structures

- `struct san_data` stores the SAN device, bound SSAM controller, ACPI connection info, and SSAM event notifiers for battery and thermal events.
- `struct san_rqsg_if` provides a global dGPU notifier interface with an RW semaphore, provider device pointer, and blocking notifier head.
- Exported APIs are `san_client_link()`, `san_dgpu_notifier_register()`, and `san_dgpu_notifier_unregister()`.
- `struct gsb_buffer` and nested RQST/ETWL/RQSG structures model ACPI OperationRegion payloads.
- `san_rqst()`, `san_etwl()`, and `san_rqsg()` implement the three supported SAN command values.
- `san_evt_bat_nf()` and `san_evt_tmp_nf()` translate SSAM events to ACPI `_DSM` calls.

## Control Flow

- Module init creates `san_wq` and registers the platform driver for ACPI HID `MSHW0091`.
- Probe binds to the SSAM controller, creates device links for ACPI devices depending on the SAN node, allocates `san_data`, installs a GSBUS address-space handler, registers battery and thermal SSAM event notifiers, publishes the SAN device for dGPU clients, and clears ACPI dependencies.
- ACPI OperationRegion calls enter `san_opreg_handler()`, validate command/access type, then dispatch RQST to SSAM sync requests, ETWL to kernel logging, or RQSG to the dGPU blocking notifier chain.
- Battery and thermal SSAM events call ACPI `_DSM` functions. Some battery notifications are delayed on `san_wq` to account for firmware/ACPI caching.
- Remove unpublishes the dGPU provider, removes the address-space handler, unregisters event sources, and flushes delayed work.

## Dependencies

- Uses Linux ACPI, platform device, notifier chains, device links, workqueues, delay/jiffies, RW semaphores, and unaligned helpers.
- Depends on SSAM controller APIs for binding, synchronous requests, retries, event registration, and event masks.
- Uses exported SAN types from `<linux/surface_acpi_notify.h>`.

## Integration Points

- ACPI firmware talks to this driver through the installed `ACPI_ADR_SPACE_GSBUS` handler.
- SSAM battery and thermal event streams are registered against the SAM event registry.
- dGPU-related consumers link to the SAN provider and register notifiers through the exported API.
- ACPI dependency clearing allows dependent devices to enumerate after the SAN shim is ready.

## Risks

- The global `san_rqsg_if.dev` setter only accepts a non-NULL device once; the remove path calls it with NULL but the helper returns `-EBUSY` and does not clear the pointer, which is a notable lifetime risk in this implementation.
- Suspended-device handling has a BAS base-state quirk that returns a guessed laptop-mode state for one command instead of waking the EC.
- ACPI intentionally receives buffer/integer arguments in forms that can trigger ACPICA warnings; comments say those warnings are expected.
- Delayed battery work copies variable-length event data and must be flushed after notifier unregister to avoid use-after-free of device context.
- RQST response capacity is capped to an 8-bit GSB response size; oversized firmware expectations cannot be satisfied.

## Test/Build Signals

- Build signal: requires SSAM controller APIs, ACPI GSBUS support, platform driver support, and exported SAN header types.
- Runtime signal: binding to `MSHW0091` should install the OperationRegion handler, clear dependencies, and register BAT/TMP event notifiers.
- Behavioral tests should cover ACPI RQST requests, ETWL logging, RQSG notifier delivery, battery `_DSM` relays, thermal trip relays, and removal with delayed work flushed.
- Trace/log signals include errors for invalid packages, unsupported SAN command values, failed SSAM requests, and failed ACPI `_DSM` results.
