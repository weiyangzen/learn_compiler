# Research: sources/linux/drivers/platform/x86/asus-armoury.c

## Purpose

`asus-armoury.c` exposes ASUS Armoury-style firmware settings through the firmware attributes class. It discovers supported ASUS WMI device IDs, creates per-feature sysfs attribute groups, validates and sends WMI state changes, tracks pending reboot requirements, and initializes ROG power tunable defaults from DMI-specific limits.

## Important APIs/Data Structures

- `struct asus_armoury_priv` stores the firmware attributes device/kset, eGPU mutex, AC/DC ROG tunables, and selected mini-LED/GPU mux device IDs.
- `struct rog_tunables` stores current tunable values and points to DMI-derived `struct power_limits`.
- `armoury_has_devstate()`, `armoury_get_devstate()`, and `armoury_set_devstate()` are the core WMI presence/read/write helpers.
- `armoury_attr_uint_store()` and `armoury_attr_uint_show()` are generic integer sysfs helpers exported to macros in the header.
- Custom sysfs handlers cover mini-LED mode, GPU mux mode, dGPU disable, eGPU enable, APU memory, and ROG power tunables.
- `asus_fw_attr_add()` creates the firmware attributes device, top-level `pending_reboot`, and supported feature groups.

## Control Flow

Module init obtains the ASUS WMI management UID and rejects legacy `ASUSWMI` mode because this driver needs DSTS-based access. It initializes ROG tunables from the DMI power limit table, then creates the firmware attributes device and kset. Feature discovery probes WMI device IDs before creating each sysfs group. Mini-LED and GPU mux have alternative device IDs, while generic groups are listed in `armoury_attr_groups[]`.

Sysfs writes parse user input, validate ranges or enum indexes, and call `armoury_set_devstate()`. GPU-related paths add ordering checks: GPU mux refuses dGPU mode while dGPU is disabled or eGPU enabled; dGPU disable refuses when the mux is in dGPU mode; eGPU enable checks connection status, mux state, WMI result codes, and rescans PCI after changes. Reboot-sensitive settings call `asus_set_reboot_and_signal_event()`, setting `pending_reboot` and emitting a change uevent.

## Dependencies

The file depends on ASUS WMI platform data, the local `asus-armoury.h` macros and DMI power table, `firmware_attributes_class.h`, sysfs/kobject APIs, DMI, PCI rescan APIs, power supply state, bitfield helpers, and mutex guard helpers. It imports the `ASUS_WMI` namespace.

## Integration Points

The user-visible integration point is `/sys/class/firmware-attributes/asus-armoury/attributes`. Firmware integration is through ASUS WMI DSTS and set-devstate calls. DMI integration supplies board-specific power tunable bounds. PCI integration rescans buses after eGPU state changes. Power supply integration selects AC or DC tunable state when reading or writing ROG tunables.

## Risks

The file intentionally gates unsafe APU memory values, but other WMI calls still depend on firmware correctness. The mini-LED show path reads `mode` but then uses `FIELD_GET(ASUS_MINI_LED_MODE_MASK, 0)`, which always extracts from zero and appears unable to report the actual mode. Global singleton state means multiple matching devices are not represented independently. eGPU/dGPU/mux ordering is complex and can still depend on model-specific firmware behavior. Power tunable sysfs group creation depends on DMI limit completeness; missing max values hide attributes.

## Test/Build Signals

Build coverage requires ASUS WMI support, firmware attributes class support, DMI, PCI, power supply, and the local header. Runtime signals include creation of the `asus-armoury` firmware attributes device, presence of only WMI-supported groups, working `pending_reboot` updates for mux/panel/APU/eGPU changes, valid rejection of out-of-range tunables, and PCI rescan after eGPU changes. Model-specific testing should verify AC/DC power tunables choose the correct limit set.
