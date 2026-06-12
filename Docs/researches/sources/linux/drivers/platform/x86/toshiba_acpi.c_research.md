# Research: sources/linux/drivers/platform/x86/toshiba_acpi.c

## Purpose

`toshiba_acpi.c` is the main Toshiba laptop ACPI extras driver. It binds to Toshiba ACPI HIDs, bridges Toshiba firmware HCI/SCI calls to Linux subsystems, and exposes hotkeys, backlight, LEDs, fan control, fan RPM, accelerometer axes, touchpad control, USB sleep features, WWAN rfkill, cooling mode, battery charge threshold, legacy proc files, and a misc ioctl compatibility interface.

## Important APIs/Data Structures

- `struct toshiba_acpi_dev` is the central driver state. It stores ACPI method selection, input/backlight/LED/misc/rfkill/IIO/hwmon objects, feature flags, keyboard-backlight state, USB sleep-charge state, hotkey state, and DMI-driven behavior.
- `tci_raw` is the low-level six-word Toshiba Configuration Interface call wrapper. `hci_read`/`hci_write` build HCI get/set requests; `sci_open`, `sci_close`, `sci_read`, and `sci_write` manage SCI operations.
- HCI/SCI constants define firmware registers such as `HCI_LCD_BRIGHTNESS`, `HCI_SYSTEM_EVENT`, `HCI_WIRELESS`, `HCI_ACCELEROMETER`, `SCI_KBD_ILLUM_STATUS`, `SCI_USB_SLEEP_CHARGE`, and `SCI_TOUCHPAD`.
- `toshiba_acpi_keymap` and `toshiba_acpi_alt_keymap` map firmware scancodes to Linux input keys.
- Sysfs attributes are collected in `toshiba_attr_group` and hidden dynamically by `toshiba_sysfs_is_visible`.
- `toshiba_iio_accel_channels` exposes X/Y/Z accelerometer raw channels.
- `toshiba_acpi_fops` exposes `TOSH_SMM` and `TOSHIBA_ACPI_SCI` ioctl bridging through the misc device `toshiba_acpi`.
- `battery_hook` adds `charge_control_end_threshold` to battery power supplies when battery charge mode is supported.

## Control Flow

Module init runs `toshiba_dmi_init`, creates `/proc/acpi/toshiba`, and registers the platform driver. Probe is singleton guarded by `toshiba_acpi`. It locates the firmware method (`GHCI` preferred, otherwise `SPFC`), allocates state, registers the misc device, stores driver data, then probes features by issuing HCI/SCI reads and writes.

Hotkeys are enabled early unless disabled by module parameter or superseded by the Toshiba WMI event GUID. `toshiba_acpi_setup_keyboard` enables firmware hotkey reporting, selects the sparse keymap, optionally installs an i8042 filter that calls EC method `NTFY`, determines whether events are queried by `INFO` or `HCI_SYSTEM_EVENT`, and registers the input device.

Feature setup is mostly probe-and-register: backlight is registered only if reads and writes work and ACPI backlight policy selects vendor; illumination, eco, and keyboard backlight create LED devices when supported; accelerometer registers an IIO device; fan RPM may register hwmon; WWAN may register rfkill; sysfs and proc entries are created after feature detection; the ACPI notify handler is installed; finally the global pointer is assigned and the battery hook is registered if supported.

Notifications route event `0x80` to hotkey processing unless the WMI GUID is present. Other known events log dock, thermal, SATA, and keyboard-backlight changes, update sysfs or LED hardware-changed state where needed, and generate ACPI netlink events. Suspend disables hotkeys; resume re-enables hotkeys, refreshes WWAN rfkill hardware state, and optionally turns the panel on for DMI-quirked models.

Remove deregisters the misc device, proc entries, ACPI notify handler, hwmon, IIO, sysfs, i8042 filter, input, backlight, LEDs, rfkill, battery hook, global pointer, and allocated state.

## Dependencies

The driver depends on ACPI platform matching and method evaluation, WMI GUID detection, DMI quirks, input sparse-keymap, i8042 filters, backlight, LED class, rfkill, IIO, hwmon, procfs, misc devices, ACPI battery hooks, power supply sysfs groups, and PM sleep hooks.

## Integration Points

- ACPI match table binds to `TOS6200`, `TOS6207`, `TOS6208`, and `TOS1900`.
- `/proc/acpi/toshiba` exposes legacy files for LCD brightness, video output, fan, keys, and version.
- `/sys` feature attributes are exposed under the ACPI device when supported by firmware.
- `Toshiba input device` reports hotkeys through sparse-keymap.
- Backlight registers as `toshiba`; LEDs include illumination, keyboard backlight, and eco mode; hwmon exposes fan RPM; IIO exposes accelerometer axes; rfkill exposes Toshiba WWAN.
- The battery hook maps Toshiba charge mode to `charge_control_end_threshold` values of `80` or `100`.

## Risks

- The driver is large and stateful, with many optional registrations; cleanup ordering is critical and spans several kernel subsystems.
- Some proc write validation uses combined `sscanf` and range checks with `&&`, making malformed or out-of-range handling easy to misread and potentially weaker than intended.
- `toshiba_acpi` is a global pointer used by hwmon, IIO, battery, ioctl, and workqueue paths, so lifetime and ordering are important.
- Feature detection often treats firmware failures as unsupported; real firmware errors can silently remove functionality.
- SCI open/close behavior has compatibility exceptions for firmware returning `TOS_NOT_SUPPORTED`, increasing ambiguity between absent SCI and quirky SCI.
- Battery threshold sysfs is a coarse mapping: values below `90` select firmware mode `1`, while higher values select mode `0`.
- Hotkey support splits across ACPI notify, WMI exclusion, INFO/HCI polling, and optional i8042 filter paths, making regressions hardware-specific.

## Test/Build Signals

Build coverage requires ACPI, platform device, procfs, misc device, input sparse-keymap, backlight, LED, rfkill, IIO, power supply, ACPI battery hook, WMI, DMI, i8042, PM, and optionally HWMON. Runtime signals include finding `GHCI` or `SPFC`, creation of `/proc/acpi/toshiba`, misc device `toshiba_acpi`, feature-specific sysfs visibility, hotkey input events, optional backlight/LED/IIO/hwmon/rfkill devices, ACPI notification processing, DMI quirk application, and clean remove without leaving registered subsystem objects.
