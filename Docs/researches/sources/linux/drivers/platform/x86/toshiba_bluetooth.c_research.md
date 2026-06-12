# Research: sources/linux/drivers/platform/x86/toshiba_bluetooth.c

## Purpose

`toshiba_bluetooth.c` implements a Toshiba ACPI Bluetooth enable/rfkill driver for HID `TOS6205`. It detects whether a real Bluetooth device is present, synchronizes firmware Bluetooth status, exposes an rfkill switch, reacts to ACPI notifications, and disables the Bluetooth device on removal.

## Important APIs/Data Structures

- `struct toshiba_bluetooth_dev` stores the ACPI device, rfkill object, and decoded firmware state bits: `killswitch`, `plugged`, and `powered`.
- Firmware status bits are defined by `BT_KILLSWITCH_MASK`, `BT_PLUGGED_MASK`, and `BT_POWER_MASK`.
- `toshiba_bluetooth_present` checks `_STA` because some BIOSes expose fake `TOS6205` devices.
- `toshiba_bluetooth_status` reads `BTST`; `toshiba_bluetooth_enable` executes `AUSB` then `BTPO`; `toshiba_bluetooth_disable` executes `BTPF` then `DUSB`.
- `toshiba_bluetooth_sync_status` centralizes status decoding for probe, rfkill operations, polling, notifications, and resume.
- `rfk_ops` exposes `.set_block` and `.poll` to the rfkill core.

## Control Flow

`module_platform_driver` registers `toshiba_bt_rfkill_driver`. Probe obtains the ACPI companion, validates presence through `_STA`, allocates driver state, decodes initial `BTST`, allocates an rfkill device named `Toshiba Bluetooth`, sets its hardware state from the killswitch bit, registers it, and installs an ACPI notify handler.

When userspace blocks or unblocks rfkill, `bt_rfkill_set_block` refreshes firmware state, ignores software requests if the hardware killswitch is off, and otherwise calls the ACPI enable or disable sequence. Polling and ACPI notifications both refresh state and update the rfkill hardware state. Resume performs the same synchronization. Remove removes the ACPI notify handler, unregisters/destroys rfkill, frees state, and calls `toshiba_bluetooth_disable`.

## Dependencies

The driver depends on ACPI method evaluation, platform ACPI matching, rfkill, and PM sleep hooks. It relies on Toshiba-specific ACPI methods `_STA`, `BTST`, `AUSB`, `BTPO`, `BTPF`, and `DUSB`.

## Integration Points

- ACPI match table binds to `TOS6205`.
- Rfkill integration exposes a Bluetooth rfkill device with hardware-state updates.
- ACPI device notifications trigger rfkill hardware-state refreshes.
- PM resume resynchronizes rfkill state after sleep.

## Risks

- ACPI notification events are not filtered by event code; any device notification triggers a status sync.
- Remove always calls `toshiba_bluetooth_disable`, which intentionally powers down/detaches Bluetooth after unregistering rfkill.
- The driver trusts `BTST` bit semantics; firmware variants with different bit layout would misreport hardware/software state.
- Allocation uses non-devm state and manual unwind, so probe failure paths must remain ordered with rfkill and notify registration.

## Test/Build Signals

Build coverage requires ACPI, platform device, rfkill, and PM support. Runtime signals include binding to `TOS6205`, `_STA` confirming presence, successful `BTST` reads, rfkill device `Toshiba Bluetooth` appearing, correct hardware-block changes when the killswitch changes, enable/disable ACPI method calls from rfkill, and resume synchronization.
