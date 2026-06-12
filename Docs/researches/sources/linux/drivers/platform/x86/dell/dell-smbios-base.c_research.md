# Research: sources/linux/drivers/platform/x86/dell/dell-smbios-base.c

## Purpose
`dell-smbios-base.c` is the common Dell SMBIOS calling-interface broker. It discovers Dell calling-interface tokens from DMI, registers WMI/SMM backends, filters userspace-accessible calls, exposes token metadata through sysfs, and exports helper APIs used by Dell platform drivers.

## Important APIs/Data Structures
`struct smbios_device` records registered backend devices with priority and call function. `struct smbios_call` and `struct token_range` implement command/token whitelist and blacklist policy. `struct token_sysfs_data` backs per-token `location` and `value` sysfs attributes. Important exports include `dell_smbios_call()`, `dell_send_request()`, `dell_fill_request()`, `dell_smbios_find_token()`, notifier registration, and `dell_smbios_class_is_supported()`.

## Control Flow
`dell_smbios_init()` rejects non-Dell systems, walks DMI tables for type `0xda` tokens and supported command bits, registers a platform device, initializes WMI and SMM backends, requires at least one backend, deduplicates tokens, and creates token sysfs entries. `dell_smbios_call()` selects the highest-priority registered backend and invokes it under `smbios_mutex`. `dell_smbios_call_filter()` validates command class, supported-command bitmap, command blacklist, token existence, token blacklist/whitelist, and caller capabilities.

## Dependencies
The base depends on DMI, platform devices, mutexes, capabilities, sysfs, and optional backend init functions declared in `dell-smbios.h`. It relies on UAPI definitions for `struct calling_interface_buffer` and class/select constants.

## Integration Points
`dell-laptop.c`, `dell-pc.c`, and SMBIOS backend files use the exported helpers. `dell-smbios-wmi.c` and `dell-smbios-smm.c` register themselves as backends, with WMI priority higher than SMM.

## Risks
Filtering is security-sensitive because SMBIOS calls can alter firmware state. Backend selection currently chooses the highest priority while holding a global mutex, so slow firmware calls serialize all users. Token sysfs construction allocates many dynamic attribute names and must unwind cleanly. The local source has a duplicated debug line but no obvious semantic effect.

## Test/Build Signals
Build with WMI-only, SMM-only, both, and no-backend configurations. Runtime tests should verify non-Dell rejection, token parsing and duplicate zeroing, sysfs token permissions, backend priority selection, command filtering for blacklisted and whitelisted calls, and notifier delivery.
