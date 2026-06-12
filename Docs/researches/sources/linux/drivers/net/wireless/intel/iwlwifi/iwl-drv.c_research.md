# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-drv.c

## Purpose
This file implements the common iwlwifi driver core: module setup, firmware filename selection, asynchronous firmware loading, legacy and TLV firmware parsing, firmware image allocation, debug TLV integration, op-mode selection/start/stop, shared module parameters, and op-mode registration.

## Important APIs/Data Structures
Public APIs are `iwl_drv_is_wifi7_supported`, `iwl_drv_get_fwname_pre`, `iwl_drv_start`, `iwl_drv_stop`, `iwl_opmode_register`, and `iwl_opmode_deregister`. It exports `iwlwifi_mod_params`. Core local state is `struct iwl_drv`, which owns loaded `struct iwl_fw`, current op mode, transport pointer, firmware index/name, completion, and optional debugfs entries.

Firmware parsing uses `struct fw_sec`, `struct fw_img_parsing`, `struct fw_sec_parsing`, `struct iwl_tlv_calib_data`, and `struct iwl_firmware_pieces`. Helper flows include firmware descriptor allocation/free, ucode deallocation, firmware API range selection, firmware-name prefix generation from CSR HW/RF IDs, v1/v2 parsing, TLV parsing, and ucode memory allocation.

## Control Flow
`iwl_drv_start` allocates `struct iwl_drv`, initializes debugfs/debug domains, and requests the newest supported firmware. `iwl_request_firmware` selects an API/core version, builds `<prefix>-<api>.ucode`, and starts asynchronous `request_firmware_nowait`. `iwl_req_fw_callback` initializes defaults, parses the firmware, validates loaded core version against supported range, allocates firmware images, copies debug TLVs, loads optional external debug TLVs, chooses DVM/MVM/MLD op mode, starts it if registered, or requests the module.

On failure, the callback releases firmware and either tries the next API version or unbinds the device. `iwl_drv_stop` waits for firmware loading to complete, stops the op mode, frees firmware/debug resources, removes debugfs, and frees the driver object. Module init initializes op-mode lists and registers PCI; exit unregisters PCI and cleanup state.

## Dependencies
The file depends on firmware loader APIs, DMA/vmalloc/kvmalloc memory helpers, module/debugfs support, CSR hardware IDs, transport and op-mode interfaces, firmware image/TLV APIs, debug TLV handling, configuration tables, module parameters, and PCI registration functions.

## Integration Points
PCI probe code calls `iwl_drv_start`; remove paths call `iwl_drv_stop`. Op-mode modules call `iwl_opmode_register` and `iwl_opmode_deregister`. Transport state supplies HW/RF IDs and receives loaded firmware/debug state. Firmware files and optional `iwl-debug-yoyo.bin` come from userspace firmware storage.

## Risks
Firmware loading is asynchronous and races with device removal, so completion and unbind paths are critical. Firmware parsing handles untrusted binary data with many length checks; missing a check can corrupt image allocation. Firmware API fallback must not underflow below minimum. Op-mode selection changes for WiFi 7 devices, so HW/RF detection must be correct. Error unwinding must release firmware buffers, debug TLVs, PNVM data, and partially allocated image sections.

## Test/Build Signals
Build with DVM, MVM, MLD, debugfs, debug TLV, and KUnit combinations. Runtime tests should cover firmware prefix generation for known HW/RF IDs, unsupported steps, firmware API fallback, invalid firmware headers/TLV lengths, legacy v1/v2 images, op-mode module late registration, start/stop during pending firmware request, and successful cleanup after parse or allocation failures.
