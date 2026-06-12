# Research: sources/linux/drivers/platform/x86/inspur_platform_profile.c

## Purpose
This file implements a WMI-backed platform profile driver for Inspur systems exposing GUID `596C31E3-332D-43C9-AEE9-585493284F5D`. It maps firmware power modes for balance, performance, and power saver to the generic Linux `platform_profile` interface.

## Important APIs/Data Structures
`struct inspur_wmi_priv` stores the bound `wmi_device` and registered platform-profile device. `enum inspur_wmi_method_ids` names the GET and SET method IDs, while `enum inspur_tmp_profile` defines firmware profile values. `inspur_platform_profile_ops` provides `.probe`, `.profile_get`, and `.profile_set` callbacks to `devm_platform_profile_register()`.

## Control Flow
Probe allocates private data, saves the WMI device, and registers profile operations. Profile reads and writes funnel through `inspur_wmi_perform_query()`, which calls `wmidev_evaluate_method()`, validates an ACPI buffer result of the expected size, and copies it back into the caller's 4-byte buffer. Set translates a Linux profile to byte 0 before invoking SET_POWERMODE; get checks the return code and translates byte 1 back to a Linux profile.

## Dependencies
The driver depends on ACPI WMI, the platform profile framework, managed allocation, and module WMI registration. Firmware must provide the Inspur GUID and return 4-byte buffers for both methods.

## Integration Points
The user-visible integration is the generic platform profile class, so desktop power-policy tooling can select profiles without Inspur-specific userspace. Device matching is via `wmi_device_id`, and asynchronous probing is preferred.

## Risks
Firmware ABI assumptions are narrow: wrong object type, wrong buffer length, missing output, or nonzero return byte all fail the operation. Only three Linux profiles are supported; other profile requests return `-EOPNOTSUPP`. The helper frees the ACPI object directly with `kfree()`, so ownership must remain consistent with WMI/ACPI allocation semantics.

## Test/Build Signals
Build coverage requires WMI and `CONFIG_PLATFORM_PROFILE`. Runtime signals include successful WMI probe, presence of `inspur-wmi` platform profile choices, and profile get/set returning valid translated values instead of `-EIO`, `-EINVAL`, or `-EBADRQC`.
