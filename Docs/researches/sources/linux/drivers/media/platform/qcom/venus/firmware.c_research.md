# Research: sources/linux/drivers/media/platform/qcom/venus/firmware.c

## Purpose
This file manages Venus firmware loading, boot, shutdown, secure/non-secure CPU state, firmware memory mapping, and firmware version validation.

## Important APIs/Data Structures
Public functions are `venus_firmware_init()`, `venus_firmware_deinit()`, `venus_boot()`, `venus_shutdown()`, `venus_firmware_cfg()`, `venus_firmware_check()`, and `venus_set_hw_state()`. Internal helpers include `venus_load_fw()`, `venus_boot_no_tz()`, `venus_shutdown_no_tz()`, and `venus_reset_cpu()`. State is stored in `core->fw` and `core->use_tz`.

## Control Flow
Firmware init chooses secure TrustZone mode unless a `video-firmware` child exists; non-secure mode creates a child platform device, configures DMA, allocates an IOMMU domain, and attaches it. Boot resolves firmware name, loads an MDT into reserved memory, starts it via SCM PAS or maps/resets it in non-secure mode, then optionally programs secure video memory protection. Shutdown calls SCM PAS shutdown or asserts CPU reset and unmaps IOMMU memory.

## Dependencies
The file depends on firmware APIs, reserved memory, IOMMU, OF platform devices, Qualcomm SCM, MDT loader, and Venus wrapper register definitions.

## Integration Points
`core.c` invokes these routines during probe, remove, shutdown, and recovery. HFI initialization depends on firmware being booted. Version checking uses `core->venus_ver`, populated by HFI message parsing.

## Risks
Firmware reserved-memory size and DMA aperture must match hardware. Secure and non-secure paths have different reset behavior. IOMMU detach/free and platform-device unregister ordering is critical. Firmware version parsing completion can block core initialization when `min_fw` is set.

## Test/Build Signals
Build requires MDT loader and SCM symbols. Runtime signals include firmware request success, reserved-memory lookup, PAS auth/reset success, IOMMU map/unmap success, firmware version acceptance, and clean reboot during SSR recovery.
