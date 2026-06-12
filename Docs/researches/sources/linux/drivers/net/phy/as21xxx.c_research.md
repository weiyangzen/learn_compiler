# Research: sources/linux/drivers/net/phy/as21xxx.c

## Purpose

This file implements the Aeonsemi AS21xxx multi-gigabit PHY driver. It handles pre-firmware generic ID matching, firmware loading, IPC command synchronization, PTP clock enablement, link status, and LED controls for multiple AS210/AS212/AS215 variants.

## Important APIs/Data Structures

- `as21xxx_drivers[]` contains an initial generic AS21xxx entry used to load firmware, followed by exact model entries with full callbacks.
- `struct as21xxx_priv` stores IPC parity state and a mutex protecting IPC access.
- `as21xxx_led_supported_pattern[]` maps exact phylib netdev trigger combinations to firmware LED events.
- IPC helpers include `aeon_ipc_send_cmd`, `aeon_ipc_send_msg`, `aeon_ipc_sync_parity`, `aeon_ipc_get_fw_version`, and `aeon_dpc_ra_enable`.
- LED callbacks provide brightness, hardware-control get/set, support checking, and polarity setting.

## Control Flow

If the PCS vendor ID is not Aeonsemi, matching falls back to generic phylib matching. If the generic AS21xxx ID is present, `as21xxx_match_phy_device()` loads firmware from the `firmware-name` property, synchronizes IPC parity, sends a final noop, and returns so the newly exposed model ID can match a later driver entry. Probe allocates private state, syncs IPC, logs firmware version, enables PTP clocking, and enables DPC rate adaptation.

## Dependencies

The driver depends on phylib Clause 45 MMD access, firmware loading, Open Firmware properties, mutexes, bitfield helpers, LED trigger constants, and generic phylib linkmode helpers.

## Integration Points

Firmware is selected by the device-tree `firmware-name` property. Phylib uses the driver table for model matching and status reads. LED class integration maps only supported exact trigger patterns. The IPC command path is the control channel for firmware features.

## Risks

The generic match path intentionally returns zero after loading firmware so matching can restart with a real model ID; changing that behavior can break first-boot discovery. IPC parity synchronization is fragile and serialized by `ipc_lock`. LED support accepts only exact predefined patterns, not arbitrary combinations. Several LED index checks use `index > AEON_MAX_LEDS`, which allows `index == AEON_MAX_LEDS` despite five LEDs being indexed 0 through 4.

## Test/Build Signals

Build signal is `CONFIG_AS21XXX_PHY` producing `as21xxx.o`. Runtime signals include firmware load from `firmware-name`, model ID changing from the generic value, firmware version logging, successful IPC noop/config commands, valid 10M through 10G status reporting, and LED rule round trips for supported patterns.
