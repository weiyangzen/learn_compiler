# Research: sources/linux/drivers/gpu/drm/radeon/ci_dpm.h

## Purpose
Defines the private CI DPM data model shared by `ci_dpm.c` and `ci_smc.c`. It declares CI-specific performance-state structures, software DPM tables, SMC table storage, capability and state flags, voltage/fan/thermal bookkeeping, constants used by the DPM implementation, and the SMC SRAM/firmware helper prototypes.

## Important APIs/data structures
`struct ci_pl` stores one hardware power level with memory clock, engine clock, PCIe generation, and lane count. `struct ci_ps` wraps up to `CISLANDS_MAX_HARDWARE_POWERLEVELS` parsed power levels plus DC compatibility and `sclk_t`. `struct ci_dpm_level`, `struct ci_single_dpm_table`, and `struct ci_dpm_table` represent enabled software DPM levels for SCLK, MCLK, PCIe, VDDC, VDDCI, and MVDD. `struct ci_power_info` is the central private state: it embeds DPM tables, voltage-control modes, boot values, SMC SRAM offsets, SMU7 SMC table images, MC register conversion tables, leakage tables, thermal limits, enable masks, capability flags, runtime flags, current/requested `radeon_ps` snapshots, and fan-control state. The header also declares `ci_copy_bytes_to_smc()`, `ci_load_smc_ucode()`, `ci_start_smc()`, `ci_reset_smc()`, `ci_program_jump_on_start()`, SMC clock control, SMC-running checks, and 32-bit SMC SRAM read/write helpers.

## Control flow
The header itself has no executable control flow, but it structures the lifecycle used by the C files. `ci_dpm_init()` allocates and fills `struct ci_power_info`; `ci_dpm_enable()` fills `smc_state_table`, `smc_mc_reg_table`, and `smc_powertune_table` before using SMC helper prototypes to upload data; runtime transitions mutate `dpm_table`, `dpm_level_enable_mask`, current/requested state fields, and feature flags; `ci_dpm_disable()` and `ci_dpm_fini()` consume the same state to stop hardware and free allocations. The SMC helper prototypes form a lower-level flow of set address, copy/read/write SRAM, load firmware, start clocks, release reset, and send table updates from `ci_dpm.c`.

## Dependencies
The header includes `ppsmc.h`, `radeon.h`, and `smu7_discrete.h`, so its structures depend on Radeon core types, PPSMC message/result types, Atom voltage tables, PCIe generation enums, and SMU7 discrete firmware table layouts. Constants such as `SMU7_MAX_LEVELS_GRAPHICS`, `SMU7_DISCRETE_MC_REGISTER_ARRAY_SIZE`, `MAX_AC_TIMING_ENTRIES`, and table structures come from those dependencies.

## Integration points
`struct ci_power_info` is stored in `rdev->pm.dpm.priv` and is the integration object between the Radeon PM core, AtomBIOS parser outputs, CI register programming, and SMC firmware. The declared SMC helper APIs are implemented by `ci_smc.c` and consumed mainly by `ci_dpm.c`. SMC offsets in `ci_power_info` link firmware header parsing to later SRAM writes for DPM, soft registers, fan tables, MC register tables, and arbitration timing tables.

## Risks
This header fixes table sizes and field types that must match firmware and VBIOS expectations; changing counts, endian-sensitive SMU7 fields, or layout assumptions can break SMC table upload. `ci_power_info` mixes persistent capabilities, mutable masks, cached hardware register values, and power-state snapshots, so stale fields can affect later transitions. Several arrays are bounded by constants such as `MAX_REGULAR_DPM_NUMBER`, `CISLANDS_MAX_LEAKAGE_COUNT`, and SMU7 maximums; callers must trim or validate VBIOS-derived counts before filling them.

## Test/build signals
Build success requires all included Radeon, PPSMC, and SMU7 discrete definitions to be compatible with these declarations. Runtime validation is indirect: CI DPM initialization must allocate and populate `ci_power_info`, firmware header offsets must fit `sram_end`, SMC helper calls must link against `ci_smc.c`, and DPM/fan/debugfs entry points in `ci_dpm.c` must observe coherent current/requested state and enable masks.
