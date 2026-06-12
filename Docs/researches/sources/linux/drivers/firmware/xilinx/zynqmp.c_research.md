# Research: sources/linux/drivers/firmware/xilinx/zynqmp.c

## Purpose
- Implements the Xilinx/AMD ZynqMP, Versal, and Versal Net firmware interface driver used by other kernel code to invoke platform-management firmware services.
- Provides exported helper APIs for power, clocks, resets, FPGA loading/status, pinctrl, boot mode, feature configuration, secure register access, notifier registration, and shutdown control.
- Owns firmware probe-time validation, SMC/HVC conduit selection, sysfs controls, debugfs setup, MFD child creation, and event-manager registration for non-ZynqMP families.

## Important APIs/Data Structures
- `do_fw_call_smc()`, `do_fw_call_hvc()`, `zynqmp_pm_invoke_fn()`, and `zynqmp_pm_invoke_fw_fn()` form the low-level SMCCC call path.
- `zynqmp_pm_feature()` and `zynqmp_pm_is_function_supported()` cache firmware feature-check results in `pm_api_features_map` using `struct pm_api_feature_data`.
- Exported `zynqmp_pm_*` helpers wrap individual PM APIs, including clock, reset, FPGA, pinctrl, node, RPU, eFUSE, notifier, secure register, SD, GEM, and shutdown operations.
- `struct zynqmp_devinfo`, `struct platform_fw_data`, and `struct zynqmp_pm_shutdown_scope` hold per-device sysfs state, platform family metadata, and shutdown-scope mapping.
- Sysfs attributes expose GGS/PGGS registers, shutdown scope, health status, and feature configuration through the firmware device.

## Control Flow
- Probe reads the device-tree `method` property, installs the SMC or HVC function pointer, selects platform family data, retrieves SiP service and PM API versions, enables feature checking when supported, and validates PM/TZ firmware versions.
- Firmware calls first pass through feature checks, then pack arguments into SMCCC registers, invoke the selected conduit, unpack return payloads, and translate firmware status codes to Linux errno values.
- Feature checking calls either `PM_FEATURE_CHECK` or `PM_API_FEATURES`, stores per-API status in a hash table, and separately caches IOCTL/QUERY bitmasks for function-level support checks.
- Probe adds the power-controller MFD child, initializes debugfs, optionally registers `xlnx_event_manager`, and populates child nodes from the firmware device tree node.
- Remove tears down MFD/debugfs state, frees cached feature-check entries, and unregisters the event-manager platform device; sync-state finalizes power management for ZynqMP-compatible firmware.

## Dependencies
- Depends on ARM SMCCC, device tree, platform devices, MFD core, generic power domains, sysfs, debugfs support from `zynqmp-debug.h`, and firmware UAPI definitions in `<linux/firmware/xlnx-zynqmp.h>`.
- Consumes firmware constants and ABI semantics for PM APIs, module IDs, payload layout, feature-check versions, and family codes.
- Relies on `xlnx-event-manager` and `zynqmp_power_controller` child drivers for event and power-domain functionality outside this file.

## Integration Points
- The ZynqMP FPGA manager and other Xilinx drivers call exported helpers such as `zynqmp_pm_fpga_load()`, clock helpers, reset helpers, and pinctrl helpers.
- Device-tree nodes compatible with `xlnx,zynqmp-firmware`, `xlnx,versal-firmware`, or `xlnx,versal-net-firmware` instantiate this driver and determine platform family behavior.
- Sysfs attributes under the firmware device provide operator access to global storage registers, shutdown scope, health status, and feature configuration.
- The power-controller MFD and optional event-manager platform devices extend this firmware endpoint into power-domain and notification subsystems.

## Risks
- Firmware ABI packing is sensitive to argument count, module ID handling, pass-through call layout, and payload indexing; mistakes can silently call the wrong firmware function.
- Feature-check caching uses `GFP_ATOMIC` and global state, so error handling and cleanup must remain correct across probe failures and module removal.
- Probe panics on too-old PM or TrustZone firmware versions, which is intentional but high impact for compatibility changes.
- Sysfs stores call firmware directly; invalid feature IDs, GGS indexes, or shutdown scopes must keep returning errors without corrupting persistent firmware state.
- `em_dev` is global and only registered on non-ZynqMP families, so unregister paths must tolerate absent or failed registration.

## Test/Build Signals
- Build coverage must include `ZYNQMP_FIRMWARE` users so exported symbols and firmware header constants remain synchronized.
- Runtime probe logs for PM API and TrustZone versions confirm conduit setup and firmware compatibility.
- Useful smoke tests include reading GGS/PGGS sysfs files, querying `zynqmp_pm_get_api_version()`, exercising feature checks for `PM_IOCTL` and `PM_QUERY_DATA`, and verifying child power-controller/event-manager devices appear as expected.
