# Research: sources/linux/drivers/input/misc/atlas_btns.c

## Purpose
This file implements ACPI button handling for Atlas wallmount touchscreen systems. It installs an ACPI address-space handler that converts firmware writes in region `0x81` into Linux input key events.

## Important APIs and Data Structures
The driver uses a global `atlas_keymap[16]` and global `input_dev`. `acpi_atlas_button_setup()` provides address-space handler setup/teardown context. `acpi_atlas_button_handler()` decodes ACPI write addresses into scan codes and key state.

`atlas_acpi_button_probe()` creates the input device and installs the handler; `atlas_acpi_button_remove()` removes it.

## Control Flow
Probe allocates an input device, maps scan codes 0 through 8 to `KEY_F1` through `KEY_F9`, registers the input device, then installs an ACPI address-space handler for region `0x81`.

When firmware writes to the region, the handler uses the low nibble of the address as the scan code and bit `0x10` as inverse key-up/key-down state. It emits `EV_MSC/MSC_SCAN`, reports the mapped key, and syncs.

## Dependencies
The driver depends on ACPI, platform devices, input core, and the ACPI ID `ASIM0000`.

## Integration Points
It is a platform driver named `Atlas ACPI`. Firmware ACPI methods integrate by writing to the custom address-space region. Userspace sees an input device named `Atlas ACPI button driver`.

## Risks
Global input state means this driver assumes a single Atlas ACPI device. The handler indexes `atlas_keymap[code]` with the low address nibble, so the firmware contract must keep codes within 0 to 15. Unexpected ACPI read operations return `AE_BAD_PARAMETER`.

## Test and Build Signals
Build requires ACPI and input. Runtime signals include successful match on `ASIM0000`, handler installation/removal, `MSC_SCAN` events, `KEY_F1` through `KEY_F9` press/release events, and no handler leaks across driver removal.
