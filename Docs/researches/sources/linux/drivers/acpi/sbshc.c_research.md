# Research: sources/linux/drivers/acpi/sbshc.c

## Purpose
Implements the ACPI SMBus host-controller driver that fronts an embedded controller-backed Smart Battery System host controller. It exposes transaction helpers for other ACPI battery/SBS code and translates EC query events into SMBus completion and alarm handling.

## Important APIs/data structures
- `struct acpi_smb_hc`: per-controller state holding the EC pointer, controller register offset, query bit, wait queue, callback, context, lock, and completion flag.
- `acpi_smbus_read()` / `acpi_smbus_write()`: exported helpers wrapping `acpi_smbus_transaction()`.
- `acpi_smbus_register_callback()` / `acpi_smbus_unregister_callback()`: exported callback registration for alarm notifications.
- `union acpi_smb_status`: decodes the SMBus status register into `status`, `alarm`, and `done` bits.
- `enum acpi_smb_offset`: register layout used relative to the EC-provided SMBus base offset.

## Control flow
- Probe path:
  - `acpi_smbus_hc_probe()` gets the ACPI companion, evaluates `_EC`, allocates `struct acpi_smb_hc`, derives the SMBus register `offset` and EC `query_bit`, and installs `smbus_alarm()` as the EC query handler.
- Transaction path:
  - `acpi_smbus_transaction()` serializes access with `hc->lock`, checks controller idle state, programs command/address/data/protocol registers, waits up to 1 second for `hc->done`, and for read protocols copies returned data bytes from the EC-backed register window.
  - Completion is signaled asynchronously by `smbus_alarm()` when the EC query reports `done` with `SMBUS_OK`; it sets `hc->done` and wakes the wait queue.
- Alarm path:
  - `smbus_alarm()` also checks the alarm bit, clears it in the controller status register, filters to charger/manager/battery device addresses, and schedules `acpi_smbus_callback()` via `acpi_os_execute()`.
- Remove path:
  - `acpi_smbus_hc_remove()` unregisters the EC query handler, waits for outstanding async callbacks, and frees the controller state.

## Dependencies
- Linux ACPI core and EC support via `acpi_evaluate_integer()`, `ACPI_COMPANION()`, `acpi_ec_add_query_handler()`, `acpi_ec_remove_query_handler()`, `acpi_os_execute()`, and `acpi_os_wait_events_complete()`.
- EC byte accessors `ec_read()` / `ec_write()`.
- Platform-driver registration with ACPI match IDs `ACPI0001` and `ACPI0005`.
- Synchronization primitives: `mutex`, `wait_event_timeout()`, and wait queues.

## Integration points
- Exported SMBus helpers are intended for sibling ACPI SBS/battery components that already hold an `acpi_smb_hc *`.
- Depends on parent device driver data containing the EC object (`dev_get_drvdata(pdev->dev.parent)`).
- Alarm callbacks are intentionally narrow: only known SBS addresses trigger the registered callback.

## Risks
- Error handling in `acpi_smbus_transaction()` mostly returns generic `-EFAULT` or `-EBUSY`, so callers get limited diagnostics.
- Reads/writes to EC-backed registers do not individually check every `smb_hc_write()` return value after the initial idle check.
- The exported interface depends on controller completion arriving through EC query delivery; misconfigured firmware can stall callers for the timeout period.
- `hc->callback` is invoked asynchronously; clients must tolerate notification after registration until `acpi_smbus_unregister_callback()` drains pending events.

## Test/build signals
- Build signal: module platform driver `acpi-smbus-hc`, GPL-licensed, with ACPI device table registration.
- Runtime signals:
  - Probe logs controller offset/query bit with `dev_info()`.
  - Missing `_EC` or missing ACPI companion fails probe.
  - Transaction timeout path returns `-ETIME`.
