# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/smu_v11_0.c

## Purpose
`smu_v11_0.c` is the common SMU 11.x support layer used by ASIC-specific PowerPlay table (PPT) implementations. It handles firmware discovery/loading, firmware status checks, VBIOS boot value extraction, SMU table allocation and teardown, power context allocation, SMC message register setup, common clock limit programming, power limit programming, thermal/MP1 interrupt handling, fan control, BACO/BAMACO transitions, reset helpers, PCIe link reporting, and deep-sleep/ULV feature toggles.

## Important APIs/Data Structures
- Firmware lifecycle: `smu_v11_0_init_microcode`, `smu_v11_0_load_microcode`, and `smu_v11_0_fini_microcode` load SMC firmware through `amdgpu_ucode_*` helpers and optionally register it with PSP firmware loading.
- Table lifecycle: `smu_v11_0_setup_pptable`, `smu_v11_0_init_smc_tables`, and `smu_v11_0_fini_smc_tables` prepare `smu_table_context` fields such as `driver_pptable`, overdrive tables, clocks/metrics/watermarks tables, and DPM contexts.
- Boot values: `smu_v11_0_get_vbios_bootup_values` reads AtomBIOS firmware info and clock info tables into `smu->smu_table.boot_values`.
- SMC messaging: most operations call `smu_cmn_send_smc_msg*`; `smu_v11_0_init_msg_ctl` wires C2PMSG registers, `smu_msg_v1_ops`, timeout, lock, and an ASIC-specific message map into `smu->msg_ctl`.
- Runtime controls include `smu_v11_0_set_soft_freq_limited_range`, `smu_v11_0_set_hard_freq_limited_range`, `smu_v11_0_set_performance_level`, `smu_v11_0_set_power_limit`, fan PWM/RPM helpers, `smu_v11_0_gfx_off_control`, and BACO helpers.

## Control Flow
Initialization typically runs through ASIC PPT callbacks into this layer: firmware is requested and optionally loaded, VBIOS boot values are collected, the PPT is selected from firmware-provided tables or VBIOS, SMC-side tables and power contexts are allocated, and the SMC message control registers are initialized. Runtime calls translate generic SMU clock, power, display, fan, and reset requests into common SMC messages after validating feature state and mapping generic IDs through ASIC-specific maps.

Interrupt control registers thermal and MP1 software interrupt sources with `amdgpu_irq_add_id`. Interrupt processing distinguishes THM thermal thresholds, SMUIO critical-temperature fault, and MP1 SMU-to-host contexts for AC/DC transitions and throttling, scheduling the relevant work items and updating `adev->pm.ac_power`.

## Dependencies
This file depends on AMDGPU core device state (`struct amdgpu_device`), SMU context structures (`struct smu_context`, table/power/DPM contexts), AtomBIOS helpers, firmware helpers, SOC15/PCIE register access macros, RAS state, common SMU helpers in `smu_cmn`, and register definitions for THM, MP1, and SMUIO blocks. It also depends on ASIC-specific callback users to provide valid clock, power, feature, and message maps before calling generic operations that require mapping.

## Integration Points
ASIC PPT files reference these functions through `struct pptable_funcs`, commonly for firmware status, SMC table teardown, power init/fini, IRQ registration, memory-pool notification, driver/tool table address programming, thermal alert, GFXOFF, BACO, reset, clock limits, power limits, and VBIOS boot value setup. The message-control initialization is called by ASIC `*_set_ppt_funcs` functions with the ASIC's `cmn2asic_msg_mapping` table.

## Risks
- Firmware and PPT selection is version-sensitive; incorrect header version handling or `pp_table_id` selection can point the SMU at an incompatible table.
- Many paths assume that ASIC-specific mapping arrays are populated; missing mappings convert into `-EINVAL` or no-op behavior.
- Register-level fan, interrupt, BACO, and PCIe operations are hardware-specific and can fail silently if applied to unsupported IP versions.
- Power-limit parameters pack controller, source, and value fields into one integer; bit layout mistakes would produce wrong firmware commands.
- Some cleanup frees many optional tables, so partial-initialization paths must keep pointers consistent to avoid leaks or stale pointers.

## Test/Build Signals
Primary build signal is successful compilation of AMDGPU SMU11 users that include this object and `smu_v11_0.h`. Runtime signals include firmware request success, `smu_v11_0_check_fw_status` returning 0, successful SMC message responses, populated sysfs clock/fan/power readings from ASIC callbacks, thermal interrupt registration, and clean suspend/resume or BACO/reset cycles on SMU11 hardware.
