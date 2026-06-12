# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mp1_v13_0.c

## Purpose

This file implements the AMDGPU MP1 system-function backend for rascore on MP1 v13.0 hardware. It adapts rascore MCA bank queries, EEPROM firmware commands, and RAS enable-mask queries to SMU/PMFW message calls.

## Important APIs/Data Structures

- `amdgpu_ras_mp1_sys_func_v13_0` exports `mp1_get_valid_bank_count`, `mp1_dump_valid_bank`, `mp1_send_eeprom_msg`, and `mp1_get_ras_enabled_mask`.
- `pmfw_eeprom_msgs[]` maps rascore `enum ras_fw_eeprom_cmd` values to SMU message types.
- Private message IDs `RAS_MP1_MSG_QueryValidMcaCeCount` and `RAS_MP1_MSG_McaBankCeDumpDW` are used for MCA CE count and dump commands.
- Uses `smu_get_ras_smu_drv()` to access a `struct ras_smu_driver` command interface.

## Control Flow

- Valid-bank count sends an MP1 message and reads the returned argument as a count.
- Bank dump builds a packed parameter from bank index and register index, sends the dump message, and reads a 64-bit register value through returned low/high words.
- EEPROM firmware messages map rascore command indices to PMFW SMU messages and pass the caller parameter/readback pointer.
- RAS enable-mask queries use the SMU RAS driver hook to fill the firmware-enabled mask.

## Dependencies

- Depends on swSMU message APIs and the `ras_smu_driver` abstraction.
- Depends on rascore's `struct ras_mp1_sys_func` contract and EEPROM command enum.
- Requires MP1 v13.0 firmware support for the listed RAS/EEPROM message IDs.

## Integration Points

- `amdgpu_ras_mgr_init_mp1_config()` installs this backend for selected MP1 13.0.x versions.
- rascore ACA, EEPROM, and enablement paths call these function pointers through `ras_core_context`.
- Integrates AMDGPU PMFW/SMU communication with generic RAS services.

## Risks

- PMFW message index mapping must remain aligned with rascore's `enum ras_fw_eeprom_cmd`; an off-by-one maps a valid request to the wrong firmware command.
- Bank dump parameter packing is firmware-specific and can silently return wrong MCA data if index widths change.
- Missing `ras_smu_driver` support produces unsupported-operation failures even when rascore is otherwise initialized.

## Test/Build Signals

- Build signal: links against swSMU RAS driver hooks and rascore MP1 config types.
- Runtime signal: valid MCA bank counts, MCA register dumps, EEPROM firmware operations, and enabled masks return without SMU command errors.
- Failure signal: SMU command failures or zero/invalid bank counts on supported hardware indicate firmware protocol mismatch.
