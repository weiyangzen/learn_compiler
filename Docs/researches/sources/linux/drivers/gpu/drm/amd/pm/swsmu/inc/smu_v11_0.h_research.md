# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0.h

## Purpose
This header declares the shared SMU 11.0 service layer used by SMU11 board implementations. It provides MMIO aperture constants, thermal policy defaults, DPM/power context structures, and exported helper prototypes for firmware loading, table setup, feature control, DPM, power limits, fan control, BACO, resets, and interrupts.

## Important APIs/Data Structures
- Aperture/register constants: `MP0_Public`, `MP0_SRAM`, `MP1_Public`, `MP1_SRAM`, `smnMP1_FIRMWARE_FLAGS`, `smnMP0_FW_INTF`, and `smnMP1_PUB_CTRL`.
- Thermal/DPM constants: `TEMP_RANGE_*`, `SMU11_TOOL_SIZE`, `MAX_PCIE_CONF`, CTF offsets, `link_width[]`, and `smu11_thermal_policy[]`.
- Context structs: `smu_11_0_max_sustainable_clocks`, `smu_11_0_dpm_tables`, `smu_11_0_dpm_context`, `smu_11_0_power_context`, and `smu_11_5_power_context`.
- Exported helpers include `smu_v11_0_init_microcode`, `smu_v11_0_init_smc_tables`, `smu_v11_0_setup_pptable`, `smu_v11_0_set_single_dpm_table`, `smu_v11_0_baco_enter`, `smu_v11_0_mode1_reset`, and `smu_v11_0_init_msg_ctl`.

## Control Flow
The header is declarative. Board-specific PPT files install their function tables, then call these shared helpers for the common control flow: initialize firmware and SMC tables, set table memory locations, enable or disable SMU features, query/build DPM tables, handle fan/power operations, and process interrupts.

## Dependencies
- Includes `amdgpu_smu.h`.
- Many prototypes are exposed only when `SWSMU_CODE_LAYER_L2` or `SWSMU_CODE_LAYER_L3` is defined.
- Uses shared types such as `smu_context`, `smu_dpm_table`, `smu_pcie_table`, `smu_temperature_range`, and `amd_dpm_forced_level`.

## Integration Points
- Directly used by `arcturus_ppt.c` and `cyan_skillfish_ppt.c` in this subset.
- DPM table structures are embedded in `smu_context->smu_dpm.dpm_context`.
- Message control initialization wires common `enum smu_message_type` to board-specific PPSMC mappings.

## Risks
- This is a wide common interface; signature or semantic changes affect multiple SMU11 ASICs.
- Thermal and PCIe constants are shared defaults and must be overridden or interpreted carefully for ASIC-specific behavior.
- Conditional prototypes mean includers must define the correct code-layer macro before including the header.

## Test/Build Signals
- Compile coverage comes from all SMU11 PPT implementations and the shared `smu_v11_0.c`.
- Link-time failures catch mismatches between prototypes here and implementations in the common SMU11 layer.
