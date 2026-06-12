# Research: sources/linux/drivers/hwmon/nct6775-platform.c

## Purpose

`nct6775-platform.c` is the platform/Super-I/O frontend for the shared NCT6775 hwmon core. It discovers Nuvoton NCT6106, NCT6116, NCT6775, NCT6776, NCT6779, and NCT679x compatible chips through Super-I/O configuration ports, selects either direct I/O access or ASUS WMI access, creates platform devices, and delegates sensor registration to `nct6775_probe()`.

It also implements platform-specific features that the common core cannot own: VID reading, intrusion/case-open control, fan input detection from Super-I/O pin configuration, optional fan debounce configuration, and suspend/resume restoration of selected registers.

## Important APIs and Data Structures

`struct nct6775_sio_data` is the frontend's discovery and access descriptor. It stores the Super-I/O port, selected logical device, chip kind, access mode, and callback table for Super-I/O operations. The callback table lets the same higher-level code use either direct I/O functions or ASUS WMI-backed functions.

The direct access path uses `superio_*()` helpers and `nct6775_reg_read()`/`nct6775_reg_write()` as regmap callbacks. The ASUS WMI path uses `nct6775_asuswmi_evaluate_method()`, `superio_wmi_*()`, and `nct6775_wmi_reg_read()`/`nct6775_wmi_reg_write()`.

Frontend-specific sysfs attributes are defined for `cpu0_vid`, `intrusion0_alarm`, `intrusion1_alarm`, `intrusion0_beep`, `intrusion1_beep`, and `beep_enable`. Alarm and beep display/storage reuse exported functions from the common core.

## Control Flow

Module init registers the platform driver, checks DMI board vendor/name for ASUS boards that require WMI, then probes Super-I/O ports `0x2e` and `0x4e`. For each discovered chip, `nct6775_find()` enters configuration mode, reads the device ID, maps it to an `enum kinds`, selects the HWM logical device, reads the base I/O address, enables the logical device if needed, enables HWM I/O mapping for newer chips, and returns the address.

If the platform should use ASUS WMI, init swaps the Super-I/O callback table to WMI implementations and skips direct I/O resource creation. Otherwise it checks ACPI resource conflicts and adds an I/O resource for the HWM register window. `platform_device_add()` triggers `nct6775_platform_probe()`.

`nct6775_platform_probe()` allocates `struct nct6775_data`, fills chip kind, Super-I/O register, base address or WMI regmap configuration, stores `sio_data` as driver data, assigns `nct6775_platform_probe_init()`, and calls the common `nct6775_probe()`.

`nct6775_platform_probe_init()` enters Super-I/O space to detect VID support, read VID, optionally enable fan debounce, call `nct6775_check_fan_inputs()`, and add the platform-only attribute group.

## Dependencies

The file depends on ACPI, DMI, hwmon sysfs helpers, hwmon VID conversion, direct port I/O, platform devices, regmap, and `nct6775.h`. It imports the `HWMON_NCT6775` namespace for common-core APIs.

## Integration Points

The key integration point is the common core's `nct6775_probe()`. This frontend determines transport, chip kind, fan/PWM presence masks, platform-only attributes, and read/write mechanics, while the core handles sensor table setup and hwmon group generation.

ASUS WMI integration is selected through DMI board-name allowlists and ACPI `_HID`/`_UID` matching. Direct Super-I/O integration uses platform resources derived from the hardware monitor logical device base address.

Power management integrates with the common cache. Suspend reads VBAT and old fan divider registers; resume re-enables the HWM logical device if needed, restores limits and selected registers, and invalidates cached readings.

## Risks

Chip and board detection is complex. The fan/PWM presence logic reads many chip-specific Super-I/O pin registers and contains DMI workarounds. A wrong condition can hide valid fan channels or expose pins assigned to other functions.

Direct I/O access can conflict with ACPI or firmware. The code checks ACPI conflicts for the HWM I/O region and uses muxed Super-I/O reservations, but forced enabling of a disabled logical device is explicitly warned as probably unusable.

ASUS WMI access depends on firmware method behavior and hard-coded DMI allowlists. If a board has an unexpected UID or method implementation, access may fall back to direct I/O or fail.

Suspend/resume restoration writes many cached limits. If the cache is stale or hardware state changed outside the driver, resume may overwrite firmware changes.

## Test and Build Signals

The file declares `MODULE_DESCRIPTION("Platform driver for NCT6775F and compatible chips")`, imports `HWMON_NCT6775`, and uses `module_init()`/`module_exit()`. Build validation should compile both ACPI-enabled and ACPI-disabled paths because WMI support is conditional.

Runtime validation should cover direct Super-I/O discovery, ASUS WMI access selection on matching DMI systems, correct chip ID mapping, resource conflict handling, creation of platform-only intrusion/beep/VID attributes, fan/PWM presence masks for each chip family, fan debounce module parameter behavior, and suspend/resume with cache invalidation.
