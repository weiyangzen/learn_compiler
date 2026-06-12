# Research: sources/linux/drivers/platform/surface/surface_platform_profile.c

## Purpose
This SSAM driver connects Surface thermal/performance firmware profiles to the generic Linux platform profile API.

## Important APIs/data structures
`enum ssam_tmp_profile` represents performance profiles used by the TMP module. `enum ssam_fan_profile` represents related fan profiles for devices that expose `has_fan`. `struct ssam_tmp_profile_info` is the packed TMP get response, and `struct ssam_platform_profile_device` stores the SSAM device, registered platform-profile device, and fan capability. The SSAM request macros define TMP profile get/set and FAN profile set commands.

## Control flow
Probe allocates driver state, stores it as SSAM drvdata, reads the `has_fan` firmware property, and registers `platform_profile_ops`. The platform profile probe callback advertises low-power, balanced, balanced-performance, and performance choices. Profile get calls the TMP get request, converts the SSAM profile ID to a Linux `platform_profile_option`, and returns it. Profile set converts the Linux choice to a TMP profile, writes it, and if fan control exists, writes the corresponding FAN profile.

## Dependencies
The driver depends on SSAM device-driver infrastructure, SSAM retry helpers, platform profile registration, endian helpers, device properties, and managed allocation.

## Integration points
It binds SSAM device ID `SSAM_SDEV(TMP, SAM, 0x00, 0x01)` and registers a device named `Surface Platform Profile` with the ACPI platform profile class. Firmware integration is split between TMP and FAN target categories.

## Risks
TMP and FAN profile numeric values differ, so conversion tables must stay separate. Profile set updates TMP before FAN; if FAN update fails, performance mode may be partially applied. Unknown firmware profile values return `-EINVAL`, and unsupported Linux options return `-EOPNOTSUPP`.

## Test/build signals
Build requires SSAM bus/device headers and platform-profile support. Runtime signals include successful `devm_platform_profile_register()`, visible profile choices, get/set sysfs behavior through the platform profile class, and SSAM retry errors if firmware commands fail.
