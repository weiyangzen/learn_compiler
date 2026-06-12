# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smumgr.h

## Purpose

`smumgr.h` is the generic PowerPlay SMU manager interface. It declares table/member enums used by hardware-manager code and exposes wrapper functions that dispatch through ASIC-specific SMU manager callback tables.

The header abstracts operations such as SMC message sending, firmware-header processing, SMC table initialization, DPM table updates, thermal/fan table setup, macro/offset lookup, and SMC stop.

## Important APIs and Data Structures

Important enums:

- `enum SMU_TABLE` identifies update targets for UVD, VCE, and BIF tables.
- `enum SMU_TYPE` distinguishes soft-register offset queries from discrete DPM table offset queries.
- `enum SMU_MEMBER` names common firmware-visible members such as handshake disables, activity averages, boot levels, low-SCLK threshold, ucode load status, and DRAM log addresses.
- `enum SMU_MAC_DEFINITION` names common maximum-count constants that ASIC-specific managers can translate to firmware-specific values.
- `enum SMU9_TABLE_ID` and `enum SMU10_TABLE_ID` name table-transfer IDs for newer SMU generations.

Important function prototypes:

- `smum_send_msg_to_smc()` and `smum_send_msg_to_smc_with_parameter()` send PPSMC messages through the active SMU manager.
- `smum_process_firmware_header()` reads firmware metadata and table offsets.
- `smum_init_smc_table()`, `smum_update_smc_table()`, `smum_update_sclk_threshold()`, `smum_update_dpm_settings()`, and `smum_smc_table_manager()` manage firmware-visible tables.
- `smum_thermal_avfs_enable()` and `smum_thermal_setup_fan_table()` connect thermal policy to firmware tables.
- `smum_populate_all_graphic_levels()`, `smum_populate_all_memory_levels()`, and `smum_initialize_mc_reg_table()` expose common DPM/MC table population hooks.
- `smum_get_offsetof()` and `smum_get_mac_definition()` translate generic enum values into ASIC-specific offsets or limits.
- `smum_is_dpm_running()`, `smum_is_hw_avfs_present()`, and `smum_stop_smc()` expose runtime state and shutdown hooks.

## Control Flow

This header does not define implementation flow, but it defines the call surface used by hardware managers:

1. A hardware manager selects and installs an ASIC-specific SMU manager implementation.
2. Firmware is processed through `smum_process_firmware_header()`.
3. Tables are initialized through `smum_init_smc_table()` and related population helpers.
4. Runtime policy changes use message wrappers, table-update wrappers, and offset/macro queries.
5. Shutdown calls `smum_stop_smc()`.

The generic enums let hardware-manager code ask for common concepts without knowing the exact structure or offset used by the active firmware.

## Dependencies

The file includes Linux integer types plus `amd_powerplay.h` and `hwmgr.h`, so all functions are expressed in terms of `struct pp_hwmgr` and PowerPlay data types.

Actual behavior depends on ASIC-specific SMU manager implementations that provide the callback bodies. The listed source set includes `ci_smumgr.c`, which implements this contract for the CI SMU path.

The message values passed through the wrappers depend on PPSMC headers such as `tonga_ppsmc.h`, `vega10_ppsmc.h`, `vega12_ppsmc.h`, and `vega20_ppsmc.h`.

## Integration Points

The header is the primary integration point between hardware managers and SMU managers. Hardware managers call these functions instead of directly poking every SMU firmware implementation.

Offset and macro translation integrates generic PowerPlay code with firmware-specific soft-register and DPM-table layouts.

The table IDs integrate newer SMU9/SMU10 table-transfer flows with generic table manager calls, while `SMU_TABLE` integrates older per-block table update paths for UVD, VCE, and BIF.

## Risks

The enum values are generic but not self-validating. If an ASIC-specific manager does not implement a member or returns zero for an unsupported offset, callers may confuse an unsupported query with a real offset zero.

Callback signature drift is a risk because this header is shared across several generations. Implementations must match the prototypes and the active `pp_smumgr_func` contract.

Message wrappers accept raw `uint16_t` message IDs. Passing a message from the wrong PPSMC generation can silently send a valid number with the wrong firmware meaning.

The table ID enums overlap numerically between generations. Callers must use the correct enum family for the active SMU generation.

## Test and Build Signals

Build validation should catch missing prototypes, callback signature mismatches, and missing type declarations in users of the interface.

Runtime validation should include successful firmware-header processing, table initialization, SMC message send/response handling, DPM running detection, UVD/VCE table updates, fan table setup, and SMC stop on supported ASICs.

Negative tests should verify unsupported offset/macro queries, unsupported table IDs, and sending messages while SMC firmware is halted or not initialized.
