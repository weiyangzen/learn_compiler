# Research: sources/linux/drivers/platform/x86/lenovo/think-lmi.c

## Purpose

`think-lmi.c` implements the Lenovo Think LMI BIOS configuration WMI driver. It discovers Lenovo firmware settings through the `BiosSetting` WMI block, exposes them through the platform firmware attributes class under a `thinklmi` device, and provides sysfs operations for reading and changing BIOS attributes, authentication passwords, certificate authentication material, pending reboot state, save mode, and an optional debug command path.

The driver is built around Lenovo-specific WMI GUIDs for BIOS setting enumeration, setting updates, save operations, password queries and updates, valid value queries, opcode-based operations, debug commands, and certificate-based operations. It normalizes BIOS string responses into Linux error codes and sysfs values, while preserving firmware-specific command formats when issuing WMI calls.

## Important APIs and Data Structures

The file's central state is the static global `tlmi_priv` of type `struct think_lmi`, guarded for multi-step WMI mutations by `tlmi_mutex`. Capability booleans in this structure are populated during probe by checking `wmi_has_guid()` for the relevant Lenovo GUIDs. The same state owns the firmware attribute objects, authentication objects, password configuration snapshot, save mode, pending change flags, ThinkCenter mode flag, and selected certificate GUID table.

Important helper tables include `thinkpad_cert_guid` and `thinkcenter_cert_guid`, which select platform-specific certificate operation GUIDs, `tlmi_errs`, which maps exact BIOS return strings to Linux errno values, `encoding_options`, which maps password encodings to `"ascii"` and `"scancode"`, and `level_options`, which maps HDD/NVMe password levels to `"user"` and `"master"`.

Core WMI helpers are:

- `tlmi_simple_call()`: executes a Lenovo WMI method with a string argument, intentionally calls the method twice as a BIOS compatibility workaround, extracts the returned status string, and maps it to errno.
- `tlmi_extract_error()`: validates an ACPI string return object and converts it through `tlmi_errstr_to_err()`.
- `tlmi_extract_output_string()`: validates and duplicates ACPI string output.
- `tlmi_setting()`: queries one indexed BIOS setting through `wmidev_block_query()`.
- `tlmi_get_bios_selections()`: calls Lenovo's selections method for a setting name.
- `tlmi_get_pwd_settings()`: queries password configuration into `struct tlmi_pwdcfg`, accepting both core-only and extended ThinkStation-sized buffers.

Sysfs object conversion uses `to_tlmi_pwd_setting()` and `to_tlmi_attr_setting()` to recover containing `struct tlmi_pwd_setting` and `struct tlmi_attr_setting` instances from kobjects. Attribute and authentication sysfs groups are defined through `tlmi_attr_group` and `auth_attr_group`, with visibility controlled by `attr_is_visible()` and `auth_attr_is_visible()`.

## Control Flow

Driver entry is through `module_wmi_driver(tlmi_driver)`. The WMI device table matches `LENOVO_BIOS_SETTING_GUID`, causing `tlmi_probe()` to run for systems exposing the BIOS setting block. Probe calls `tlmi_analyze()` first, then `tlmi_sysfs_init()`.

`tlmi_analyze()` performs capability discovery by checking WMI GUID availability. It then iterates up to `TLMI_SETTINGS_COUNT` indices, calls `tlmi_setting()` for each valid BIOS setting, strips the current value from the returned `"Item,Value"` string, sanitizes display names by replacing `/` with `\`, and optionally loads possible values either from `GetBiosSelections` or from older ThinkStation `[Optional:...]` text. Possible values are converted from comma separators to semicolon separators for the firmware attributes ABI.

After settings are discovered, `tlmi_analyze()` queries password configuration with `tlmi_get_pwd_settings()` and allocates authentication records with `tlmi_create_auth()`. Admin and power-on authentication objects are always created if password settings were retrieved. System, HDD, and NVMe authentication objects are created only when opcode support is available. HDD and NVMe objects also derive default device indexes from extended password bitmaps when present. Certificate support selects ThinkPad or ThinkCenter GUID tables and marks installed certificate state from the BIOS password mode/state fields.

`tlmi_sysfs_init()` creates the firmware attributes class device named `thinklmi`, creates `attributes` and `authentication` ksets, registers one kobject per discovered BIOS setting, and adds top-level files such as `pending_reboot` and `save_settings`. It conditionally exposes `debug_cmd` when both BIOS debug support and the `debug_support` module parameter are enabled. Authentication kobjects are created for `Admin`, `Power-on`, and, when opcode support exists, `System`, `HDD`, and `NVMe`.

Attribute reads call back into firmware. `current_value_show()` queries the BIOS setting by index, validates the `"item,value"` format, strips workstation option suffixes after `;`, and emits only the value. `possible_values_show()`, `display_name_show()`, and `type_show()` emit cached metadata. `type_show()` reports `enumeration` when possible values exist and contain `;`, otherwise `string`.

Attribute writes through `current_value_store()` strip newline input, take `tlmi_mutex`, and choose one of three update paths. If admin certificate authentication is active, the driver sends `Item,Value,Signature` to the certificate set GUID and either marks a bulk save pending or immediately calls the certificate save GUID. If opcode support is active, it optionally preloads the admin password through `WmiOpcodePasswordAdmin`, calls the normal SetBiosSetting method, and saves immediately unless in bulk mode. Otherwise, it uses the older password string format with password, encoding, and keyboard language embedded in the SetBiosSetting and SaveBiosSettings arguments. Successful writes mark `pending_changes` and generate a `KOBJ_CHANGE` uevent.

Authentication sysfs stores support staging the current password, setting a new password, changing encoding and keyboard language, selecting HDD/NVMe index and level, writing certificate signatures, installing/updating/clearing certificates, converting certificate authentication back to password authentication, and reading certificate thumbprints. Password changes use the opcode interface when available, building password type names such as `uhdp%d`, `mhdp%d`, `udrp%d`, and `adrp%d` for indexed storage devices. Otherwise they call the legacy `SetBiosPassword` method with `PasswordType,CurrentPassword,NewPassword,Encoding,KbdLang;`.

`save_settings_store()` switches between single-save and bulk-save modes or performs an explicit save when written with `"save"`. Explicit saves follow the same certificate, opcode, or legacy password authentication split used by attribute writes. A successful explicit save clears `save_required`, sets `reboot_required`, marks pending changes, and emits a change uevent.

Removal through `tlmi_remove()` calls `tlmi_release_attr()` and unregisters the class device. `tlmi_release_attr()` removes top-level sysfs files, puts all attribute and authentication kobjects, unregisters both ksets, and frees stored admin certificate signatures.

## Dependencies

This file depends on Linux ACPI and WMI APIs: `wmi_has_guid()`, `wmi_query_block()`, `wmi_evaluate_method()`, `wmidev_block_query()`, `struct wmi_device`, and the module WMI driver registration macros. It depends on kobject, kset, sysfs, and device class infrastructure to expose firmware attributes and authentication controls.

The driver includes `../firmware_attributes_class.h` and creates a device in `firmware_attributes_class`, so it integrates with the platform firmware attributes ABI rather than inventing a private top-level class. It also depends on the shared declarations in `think-lmi.h` for constants and structure layouts.

Other kernel dependencies visible in this file include ACPI object handling, DMI serial lookup for certificate clearing, capability checks through `capable(CAP_SYS_ADMIN)`, string helpers such as `kstrdup_and_replace()`, `sysfs_match_string()`, `strreplace()`, and memory allocation helpers such as `kzalloc_obj()`, `kasprintf()`, and `kfree_sensitive()`.

## Integration Points

The main user-visible integration point is the firmware attributes sysfs device `thinklmi`, with an `attributes` kset containing discovered BIOS settings and an `authentication` kset containing password/certificate control objects. Attribute names are derived from firmware names, with `/` replaced to avoid invalid sysfs path components and duplicate or reserved names rejected.

The firmware integration point is Lenovo WMI. The driver speaks several string protocols: normal BIOS setting changes, save calls, password changes, opcode commands, certificate install/update/clear commands, certificate-based setting changes, and certificate thumbprint queries. The file contains platform-specific GUID selection for ThinkPad-like and ThinkCenter-like certificate implementations.

User-space integration is event-driven as well as file-based. When writes create pending firmware changes, the driver sends a `KOBJ_CHANGE` event on the class device so user-space can re-check reboot state.

## Risks

The driver depends on exact firmware return strings for errno mapping. Unrecognized status strings become `-EPERM`, which is conservative but may obscure firmware-specific failures.

`tlmi_simple_call()` intentionally duplicates WMI method calls. That matches documented driver behavior for BIOS compatibility, but any future method added to this helper must be safe to execute twice or must be handled separately.

The file keeps sensitive authentication material in per-authentication structures, including current passwords and certificate signatures. Some temporary buffers are freed with `kfree_sensitive()`, but not every stored field is wiped on release; this is a sensitive-state lifetime concern inherent to the sysfs staging model.

Several paths depend on global singleton state. This matches the driver model for the matched Lenovo WMI interface, but it means multiple simultaneous devices or re-probe behavior would need careful scrutiny.

Certificate support has platform-specific behavior. ThinkCenter mode uses different GUIDs and a different install argument format, while multicertificate mode prepends `SVC` or `SMC`. Mistakes in password mode interpretation can route certificate commands to the wrong role.

Bulk save mode blocks further attribute writes after a reboot-requiring save has happened. This protects firmware state, but user-space must understand the `save_settings` state machine or writes can fail with `-EPERM`, `-ENOENT`, or `-EOPNOTSUPP`.

## Test and Build Signals

The file declares `MODULE_DEVICE_TABLE(wmi, tlmi_id_table)`, defines a `struct wmi_driver`, and registers it with `module_wmi_driver()`, so basic build validation should catch mismatches in WMI driver callbacks, module metadata, and symbol availability.

Compile-time coverage should include the local header because this file uses every major structure from `think-lmi.h`: `struct think_lmi`, `struct tlmi_attr_setting`, `struct tlmi_pwd_setting`, `struct tlmi_pwdcfg`, `struct tlmi_cert_guids`, and enum constants for save modes, encodings, and password levels.

Runtime test signals are mostly sysfs and firmware dependent. On hardware exposing `LENOVO_BIOS_SETTING_GUID`, probe should create the `thinklmi` firmware attributes device, populate `attributes`, create at least `Admin` and `Power-on` authentication entries after password settings are read, and expose `pending_reboot` plus `save_settings`. Systems with opcode support should additionally expose `System`, `HDD`, and `NVMe` authentication objects. Systems with certificate support should expose certificate files only for supported roles as controlled by `auth_attr_is_visible()`.

Functional tests should verify read-only paths first: setting enumeration, current value reads, possible value formatting, password settings, and certificate thumbprints where available. Mutation tests require administrative capability and real Lenovo firmware, and should cover single-save writes, bulk-save plus explicit save, password update formats, certificate-authenticated setting changes, pending reboot uevents, and remove-path cleanup.
