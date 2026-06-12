# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smumgr.c

## Purpose

This file is the generic PowerPlay SMU manager dispatch layer. It declares required AMDGPU SMU firmware blobs and provides wrapper functions that call the active ASIC-specific `struct pp_smumgr_func` callbacks through `hwmgr->smumgr_funcs`. It centralizes optional-callback defaults and serializes mailbox messages with `hwmgr->msg_lock`.

## Important APIs/Data Structures

- `MODULE_FIRMWARE(...)`: declares firmware files for Bonaire, Hawaii, Topaz, Tonga, Fiji, Polaris, VegaM, Vega10, Vega12, and Vega20 SMU firmware variants.
- Generic wrapper APIs:
  - thermal and fan: `smum_thermal_avfs_enable()`, `smum_thermal_setup_fan_table()`
  - DPM/table updates: `smum_update_sclk_threshold()`, `smum_update_smc_table()`, `smum_init_smc_table()`, `smum_populate_all_graphic_levels()`, `smum_populate_all_memory_levels()`, `smum_initialize_mc_reg_table()`, `smum_update_dpm_settings()`, `smum_smc_table_manager()`
  - firmware metadata: `smum_get_offsetof()`, `smum_process_firmware_header()`, `smum_get_mac_definition()`
  - PowerPlay table transfer: `smum_download_powerplay_table()`, `smum_upload_powerplay_table()`
  - mailbox transport: `smum_send_msg_to_smc()`, `smum_send_msg_to_smc_with_parameter()`
  - status/stop: `smum_is_dpm_running()`, `smum_is_hw_avfs_present()`, `smum_stop_smc()`

The key data structure is external to this file: `hwmgr->smumgr_funcs`, a pointer to an ASIC-specific `pp_smumgr_func` table.

## Control Flow

Most wrappers are simple optional dispatchers. If the corresponding function pointer is non-NULL, the wrapper calls it and returns its result. If the pointer is absent, the wrapper returns a default that lets generic code continue: often 0, `true` for `smum_is_dpm_running()`, `false` for `smum_is_hw_avfs_present()`, and `-EINVAL` for APIs where missing implementation means the operation cannot be performed (`smum_update_dpm_settings()` and `smum_smc_table_manager()`).

Message wrappers have more involved flow. `smum_send_msg_to_smc()` validates `hwmgr`, the send callback, and the presence of `get_argument` when the caller requests a response. It locks `hwmgr->msg_lock`, calls the ASIC-specific send function, optionally reads the response argument via `get_argument`, unlocks, and returns the send result. `smum_send_msg_to_smc_with_parameter()` performs the same sequence for parameterized messages.

Firmware-header, offset, table, and thermal wrappers are intentionally thin so ASIC-specific files can implement only the operations their firmware supports.

## Dependencies

The file depends on Linux kernel module/firmware declaration facilities, kernel types, `drm/amdgpu_drm.h`, and `smumgr.h` for the `pp_hwmgr` and callback-table definitions. It assumes the broader PowerPlay hardware manager initialized `hwmgr->smumgr_funcs` and `hwmgr->msg_lock` before these wrappers are used.

## Integration Points

This is the integration boundary between hardware-manager code and ASIC-specific SMU implementations. Higher-level code calls stable `smum_*` functions; ASIC-specific files provide callback tables such as `polaris10_smu_funcs`, `smu8_smu_funcs`, or `smu10_smu_funcs`.

The message wrappers also provide the shared synchronization point for SMC mailbox access. Even when the underlying ASIC implementation uses different registers, generic callers get the same locking and response-readback behavior.

The `MODULE_FIRMWARE` declarations integrate driver build/runtime metadata with the firmware loader so required SMU blobs are known to the kernel module system.

## Risks

- Most wrappers assume `hwmgr->smumgr_funcs` itself is valid; only message wrappers check `hwmgr` and specific callbacks robustly.
- Default success for missing optional callbacks can hide unsupported operations if higher-level code expects real work to occur.
- Default `true` from `smum_is_dpm_running()` is permissive and may mask missing ASIC status callbacks.
- Message wrappers serialize only through `msg_lock`; direct ASIC code that bypasses these wrappers can race mailbox access.
- Response readback depends on ASIC callbacks implementing `get_argument`; callers requesting `resp` receive `-EINVAL` if it is absent.

## Test/Build Signals

Build signals include successful linkage of all `smum_*` wrappers with ASIC callback providers and firmware declarations. Runtime signals include initialized callback tables, no NULL dereferences when optional callbacks are absent, serialized mailbox traffic under concurrent PowerPlay operations, correct response argument propagation, and firmware-loader visibility for all declared SMU blobs.
