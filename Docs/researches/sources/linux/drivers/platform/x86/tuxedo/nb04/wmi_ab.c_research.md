# Research: sources/linux/drivers/platform/x86/tuxedo/nb04/wmi_ab.c

## Purpose
Implements a WMI-backed virtual HID LampArray device for TUXEDO NB04 notebooks, translating standardized HID lighting feature reports into vendor WMI calls that update per-key RGB keyboard lighting.

## Important APIs/Data Structures
The file defines a WMI GUID table, a HID LampArray report descriptor, ANSI and ISO keyboard lamp maps, and per-device state in `tux_driver_data_t` and `tux_hdev_driver_data_t`. Feature report structures model LampArray attributes, lamp attribute request/response, multi-update, range-update, and array control reports. It uses the HID low-level driver interface (`hid_ll_driver`), `hid_allocate_device()`, `hid_add_device()`, WMI driver registration, DMI allowlisting, and WMI helper unions from `wmi_util.h`.

## Control Flow
Module init first checks a DMI allowlist for tested TUXEDO Sirius 16 boards. On WMI probe, the driver allocates state and registers a virtual HID device. HID start queries `TUX_GET_DEVICE_STATUS` to select ANSI or ISO lamp maps. HID parse feeds the static descriptor to HID core. Feature GET reports return lamp counts and per-lamp positions/bindings. Feature SET reports cache multi-key RGB updates, split range updates into multi-updates, and send `TUX_KBL_SET_MULTIPLE_KEYS` through WMI when the HID update-complete flag is set.

## Dependencies
Depends on ACPI WMI, HID core, DMI, Linux device-managed allocation, and the NB04 WMI utility functions. The driver assumes the vendor WMI method IDs and buffer layouts declared in `wmi_util.h`.

## Integration Points
Exports a virtual HID device named "TUXEDO NB04 RGB Lighting" with virtual bus IDs. User space or OS lighting stacks interact through HID LampArray reports, while hardware updates go through WMI. Runtime binding is limited by both WMI GUID matching and DMI system matching.

## Risks
The WMI API stability and GUID uniqueness are explicitly uncertain, hence the DMI allowlist. Keyboard maps encode physical positions and key IDs manually, so layout errors affect lighting location and input binding. The multi-update cache assumes up to 120 vendor RGB entries and validates duplicates/out-of-range IDs only at the HID report layer. Intensity behavior may differ from Windows or reference implementations.

## Test/Build Signals
Compile with `CONFIG_TUXEDO_NB04_WMI_AB` and HID/WMI enabled. Runtime signals include successful DMI match, WMI probe, virtual HID registration, correct LampArray enumeration, ANSI/ISO layout detection, and visible keyboard color updates from HID feature reports. Error logs around invalid keyboard layout or WMI method failures are key diagnostics.
