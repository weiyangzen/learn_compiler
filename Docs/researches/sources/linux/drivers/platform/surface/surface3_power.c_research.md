# Research: sources/linux/drivers/platform/surface/surface3_power.c

## Purpose

This file implements the Surface 3 `MSHW0011` power IC driver. It bridges ACPI battery/adapter OperationRegion requests to I2C/SMBus accesses, creates a secondary battery I2C client, polls power state changes, and triggers ACPI DSM notifications for adapter, battery status, and battery information updates.

## Important APIs/Data Structures

- `struct mshw0011_data` stores adapter and battery I2C clients, notification mask, poll thread, charging state snapshots, trip point, and cached full capacity.
- `struct bix` and `struct bst` model ACPI battery information and battery status payloads returned through the OperationRegion.
- `struct gsb_buffer` represents the ACPI GenericSerialBus raw-process buffer used by the address-space handler.
- `mshw0011_notify()` evaluates the Surface 3 DSM GUID to signal ACPI events.
- `mshw0011_bix()`, `mshw0011_bst()`, and `mshw0011_adp_psr()` read battery/adapter state over SMBus.
- `mshw0011_space_handler()` implements the ACPI `ACPI_ADR_SPACE_GSBUS` handler for adapter and battery commands.

## Control Flow

- Probe allocates driver data for the adapter I2C client, creates the battery client at ACPI index 1, reads the notification version/mask, starts the polling thread, and installs the ACPI address-space handler.
- The poll thread sleeps for `SURFACE_3_POLL_INTERVAL`, runs `mshw0011_isr()`, and exits on stop or read error.
- The ISR reads adapter present state, battery status, and battery information; when values differ from cached state, it calls `mshw0011_notify()` with the appropriate event ID.
- ACPI OperationRegion access enters `mshw0011_space_handler()`, validates raw-process access and command destination, dispatches supported adapter/battery commands, fills `bst` or `bix` payloads, and reports result status in the GSB buffer.
- Remove unregisters the address-space handler, stops the poll thread if running, and unregisters the synthetic battery I2C client.

## Dependencies

- Uses Linux ACPI, I2C/SMBus, kthread/freezer, UUID, unaligned access, and kernel allocation APIs.
- Depends on the `MSHW0011` ACPI HID and DSM GUID `3f99e367-6220-4955-8b0f-06ef2ae79412`.
- Depends on Surface 3 reverse-engineered adapter and battery register definitions.

## Integration Points

- ACPI battery methods communicate with this driver through the installed GenericSerialBus address-space handler.
- The Linux I2C core binds the driver through `mshw0011_acpi_match` and creates the secondary battery I2C client through `i2c_acpi_new_device()`.
- ACPI receives update notifications through DSM calls when polled values change.

## Risks

- Hardware behavior is reverse-engineered; unsupported commands return `AE_BAD_PARAMETER` and may not cover every firmware path.
- The poll thread exits on the first ISR error, which can stop future notifications after transient I2C failures.
- `notify_mask` is assigned from a boolean comparison against `MSHW0011_EV_2_5_MASK`, which makes its later use as an argument intentionally narrow but easy to misread.
- OperationRegion handling trusts the ACPI-provided GSB buffer layout and must carefully maintain packed structure sizes.
- Replacement batteries without readable serial data are tolerated only for a specific `-EREMOTEIO` path.

## Test/Build Signals

- Build signal: compiles as an I2C driver with ACPI and SMBus helpers available.
- Runtime signal: binding to `MSHW0011` should create the battery I2C client, install the GSBUS handler, and allow ACPI BAT0 methods to read `_BIX` and `_BST`.
- Behavioral signals include adapter plug/unplug DSM notifications, battery status updates, full-charge-capacity change notifications, and clean poll-thread termination on remove.
- Failure signals include logged SMBus read errors, unsupported command logs, and inability to install the ACPI I2C space handler.
