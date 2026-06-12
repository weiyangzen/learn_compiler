# Research: sources/linux/drivers/platform/x86/hp/hp-bioscfg/biosattr-interface.c

## Purpose

`biosattr-interface.c` is the HP BIOS configuration transport layer. It builds UTF-16 WMI buffers for setting BIOS attributes, performs generic HP BIOS WMI queries, and registers the WMI driver for the BIOS interface GUID.

## Important APIs/Data Structures

- `struct bios_args` is the dynamically sized WMI method input wrapper with signature, command, command type, data size, and flexible data.
- `hp_set_attribute()` builds the attribute-name, value, and security/authentication buffer and sends it to BIOS.
- `hp_wmi_perform_query()` sends command-based queries to `HP_WMI_BIOS_GUID`, validates returned ACPI buffer data, maps BIOS return codes, and copies output payloads.
- `hp_ascii_to_utf16_unicode()` and `utf16_empty_string()` encode strings for firmware.
- `hp_wmi_set_bios_setting()` calls the set-BIOS-setting GUID directly.
- `hp_init_attr_set_interface()` and `hp_exit_attr_set_interface()` register/unregister the WMI driver.

## Control Flow

Attribute sysfs stores in other files call `hp_set_attribute()`. That function locks `bioscfg_drv.mutex`, finds the Setup Password authentication instance, chooses either SPM auth token or current password, calculates buffer sizes, appends UTF-16 name/value/authentication data, and calls `hp_wmi_set_bios_setting()`. Generic SPM and Sure Start operations call `hp_wmi_perform_query()`, which wraps the request in `struct bios_args`, selects a WMI method id from expected output size, evaluates the method, checks for a buffer return, converts firmware status to Linux errors, and optionally copies returned data.

## Dependencies

The file depends on WMI, ACPI object semantics, `bioscfg.h` constants/prototypes, global `bioscfg_drv`, and helpers implemented in `bioscfg.c` and `spmobj-attributes.c`.

## Integration Points

This is the write/query bridge used by every BIOS configuration sysfs store and by SPM/Sure Start read or provisioning paths. It exposes a WMI device table for `HP_WMI_BIOS_GUID`.

## Risks

Buffer sizes are firmware ABI-sensitive and must match UTF-16 length fields. Authentication handling depends on password instances being populated before writes. `hp_set_attribute()` clears no credentials itself; callers rely on the macro store path to call `hp_clear_all_credentials()`. Return-code mapping hides positive firmware codes behind Linux errors, so diagnostics depend on logged warnings.

## Test/Build Signals

Build signals include successful linkage with all helpers declared in `bioscfg.h`. Runtime signals include successful WMI driver registration, successful writes through an attribute `current_value`, correct authentication behavior with password or SPM token, and expected error mapping for invalid passwords or unsupported commands.
