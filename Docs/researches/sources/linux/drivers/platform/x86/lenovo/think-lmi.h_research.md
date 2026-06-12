# Research: sources/linux/drivers/platform/x86/lenovo/think-lmi.h

## Purpose

`think-lmi.h` defines the shared constants, enums, and state containers used by the Lenovo Think LMI BIOS configuration driver. It is the contract between the driver implementation and the data it maintains for BIOS setting enumeration, password configuration, authentication sysfs objects, certificate GUID selection, and global driver state.

The header is intentionally data-oriented. It does not implement behavior; instead it gives `think-lmi.c` fixed limits, firmware buffer layouts, per-setting structures, per-authentication structures, and a top-level `struct think_lmi` singleton layout.

## Important APIs and Data Structures

The fixed limits are:

- `TLMI_SETTINGS_COUNT`: maximum number of BIOS setting indexes scanned.
- `TLMI_SETTINGS_MAXLEN`: maximum length for setting names and display names.
- `TLMI_PWD_BUFSIZE`: password storage buffer size.
- `TLMI_LANG_MAXLEN`: keyboard language string size.
- `TLMI_INDEX_MAX`: maximum selectable HDD/NVMe index.

`struct tlmi_err_codes` maps firmware status strings to Linux errno values. The concrete table is in the C file, but this structure defines the mapping shape.

`enum encoding_option` defines password encodings supported by the driver: ASCII and scancode. `enum level_option` defines HDD/NVMe password role levels: user and master. `enum save_mode` defines the sysfs save behavior: immediate single saves, bulk mode, and the explicit save command token.

`struct tlmi_cert_guids` groups all GUID strings needed for certificate-based authentication: thumbprint query, certificate-authenticated setting and save methods, certificate-to-password conversion, certificate clearing, certificate update, and certificate install. This lets the implementation switch all certificate methods between platform families by changing one pointer.

Password configuration is split into firmware buffer layouts. `struct tlmi_pwdcfg_core` contains mode, password-state bitmap, password length bounds, supported encodings, and supported keyboards. `struct tlmi_pwdcfg_ext` contains HDD and NVMe user/master password bitmaps. `struct tlmi_pwdcfg` combines both so the driver can copy either the core-only firmware buffer or a larger extended buffer.

`struct tlmi_pwd_setting` represents one authentication sysfs object. It embeds a `struct kobject`, tracks whether the password or certificate is enabled, stores the staged current password, names the firmware password type and user-facing role, carries length limits, encoding, keyboard language, storage-device index, user/master level, certificate-installed state, and runtime certificate signatures.

`struct tlmi_attr_setting` represents one BIOS setting sysfs object. It embeds a `struct kobject`, remembers the WMI device and firmware index, stores the original firmware setting name, stores the sanitized display name used for sysfs, and optionally owns a semicolon-separated possible-values string.

`struct think_lmi` is the driver's top-level state. It records the WMI device, capability flags, save and reboot state, ThinkCenter mode, arrays of discovered settings, firmware attributes class device, attribute and authentication ksets, the latest password configuration, pointers to each authentication object, and the selected certificate GUID table.

## Control Flow

The header's structures directly shape the implementation flow in `think-lmi.c`. Probe-time analysis fills `struct think_lmi` capability flags, populates `setting[]` with `struct tlmi_attr_setting` objects, copies firmware password settings into `pwdcfg`, allocates `struct tlmi_pwd_setting` objects, and chooses a `struct tlmi_cert_guids` table when certificate support exists.

During sysfs initialization, embedded kobjects in `tlmi_attr_setting` and `tlmi_pwd_setting` are registered under the attribute and authentication ksets stored in `struct think_lmi`. Sysfs show/store handlers recover the enclosing structures from those kobjects and use the fields defined here to validate input, build firmware command strings, and report state.

The save-mode enum forms a small state machine. `TLMI_SAVE_SINGLE` means setting writes save immediately. `TLMI_SAVE_BULK` means writes mark `save_required`. `TLMI_SAVE_SAVE` is the command value used to trigger a pending bulk save.

Password configuration flow depends on the firmware mode/state fields in `tlmi_pwdcfg_core` and storage bitmaps in `tlmi_pwdcfg_ext`. The implementation uses those fields to decide which authentication objects are enabled, whether certificate authentication is installed, and which HDD/NVMe index should be selected by default.

## Dependencies

The header includes `<linux/types.h>` for fixed-width integer types and kernel booleans, and `<linux/wmi.h>` for `struct wmi_device`. It also refers to kernel object and device types through fields such as `struct kobject`, `struct device`, and `struct kset`; those are consumed by the implementation after including the normal kernel headers.

The header depends on firmware buffer layout compatibility with Lenovo WMI password settings. The core structure must remain compatible with the minimum BIOS response accepted by the implementation, while the extended structure models additional ThinkStation-style HDD and NVMe password bitmaps.

## Integration Points

The primary integration point is `struct think_lmi`, which connects WMI capability discovery, firmware attribute sysfs registration, password state, certificate support, and save-mode state in one object. All major sysfs handlers and WMI command builders in the C file read or mutate fields from this structure.

`struct tlmi_attr_setting` integrates firmware-discovered BIOS settings with sysfs. Its `name` field preserves the firmware command name, while `display_name` is safe for sysfs object creation. Its `possible_values` field provides firmware-attributes-compatible enumeration data.

`struct tlmi_pwd_setting` integrates firmware authentication state with sysfs. The same structure carries user-staged input, validation bounds, selected encoding/language, storage-device selection, certificate state, and signatures used by certificate operations.

`struct tlmi_cert_guids` is the abstraction point for platform-specific certificate GUID differences. The implementation can treat certificate operations generically once `think_lmi.cert_guid` points to the correct table.

## Risks

The fixed buffer sizes are central safety boundaries. Password length handling depends on `TLMI_PWD_BUFSIZE`, firmware-reported maximum length clamping, and callers copying with the correct destination size. Setting names and display names share `TLMI_SETTINGS_MAXLEN`, so oversized firmware strings must remain truncated safely by the implementation.

`struct tlmi_pwd_setting` stores password and signature material in memory across sysfs operations. That is necessary for staged authentication, but it increases the importance of careful cleanup and avoiding accidental exposure.

The password configuration structures mirror firmware binary layout. Any firmware change to field order, size, or semantics could cause incorrect state interpretation unless the implementation validates buffer lengths and mode values carefully.

Several pointers in `struct think_lmi` are conditionally allocated. Code using `pwd_system`, `pwd_hdd`, `pwd_nvme`, `cert_guid`, or individual settings must respect the associated capability flags and initialization paths.

The enum values are also ABI-adjacent because the C file maps them directly to sysfs strings and command behavior. Reordering them would alter behavior unless the mapping tables are updated together.

## Test and Build Signals

A successful build of `think-lmi.c` is the main compile-time signal for this header because the implementation exercises all declared structures and enums. Type errors would surface in WMI device storage, kobject registration, password configuration copying, certificate GUID table selection, save-mode handling, and sysfs field access.

Runtime validation should confirm that firmware password buffers at least as large as `struct tlmi_pwdcfg_core` are accepted and that larger buffers populate extended HDD/NVMe fields without overrunning `struct tlmi_pwdcfg`. Systems without opcode support should operate with only admin and power-on authentication objects, while opcode-capable systems should also use the system, HDD, and NVMe pointers.

Sysfs tests should verify that `display_name`, `current_value`, `possible_values`, password length limits, encoding, keyboard language, index, level, save mode, and certificate state all reflect the fields defined in this header. Removal tests should ensure every kobject-backed allocation described here is released through the implementation's release callbacks.
