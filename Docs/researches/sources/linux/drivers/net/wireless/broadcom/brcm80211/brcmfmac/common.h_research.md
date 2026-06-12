# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/common.h

## Purpose
Defines shared module-parameter structures and common setup APIs used by core, bus, firmware, DMI, OF, and ACPI paths.

## Important APIs/data structures
`struct brcmf_mp_global_t` contains the alternative firmware path. `struct brcmf_mp_device` captures per-device policy: P2P, feature-disable bitmask, firmware-signalled flow-control mode, roaming off switch, IAPP handling, probe failure override, country-code behavior, board type, platform MAC, antenna SKU, calibration blob, and bus-specific SDIO settings. Declared functions include module-parameter allocation/release, firmware preinit, current MAC programming, DMI/ACPI probes, and priority mapping helpers.

## Control flow
Device probe code asks `brcmf_get_module_param` for a populated settings object, stores it in `brcmf_pub`, and later releases it. Common preinit uses those settings to determine MAC, board type, calibration blob, and feature behavior.

## Dependencies
Includes platform device and brcmfmac platform-data headers, plus `fwil_types.h`. Conditional DMI and ACPI declarations become no-op inline stubs when those subsystems are disabled.

## Integration points
The header is included by `core.c`, `common.c`, `firmware.c`, DMI/OF/ACPI helpers, and bus modules. `brcmf_mp_global` is consumed by firmware request allocation for alternative paths.

## Risks
Because `struct brcmf_mp_device` is shared widely, field semantics must stay consistent across platform-data, device-tree, ACPI, and firmware loading code. Bus-specific union currently only exposes SDIO data.

## Test/build signals
Config combinations with and without `CONFIG_DMI` and `CONFIG_ACPI` should compile. Runtime validation comes from correct board-type selection, firmware path formation, and preinit behavior.
