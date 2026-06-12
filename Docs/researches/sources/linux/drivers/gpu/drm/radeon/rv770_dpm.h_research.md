# Research: sources/linux/drivers/gpu/drm/radeon/rv770_dpm.h

## Purpose

`rv770_dpm.h` is the Dynamic Power Management interface header for Radeon R7xx-era ASICs, especially RV770, RV740, RV730, and RV710. It defines the driver-side state containers used to translate platform power data into SMC state tables, clock register images, voltage encodings, and runtime DPM controls. The file is declarative: it contains structures, constants, and function prototypes, while implementation lives elsewhere.

## Important APIs and Data Structures

The central state structure is `struct rv7xx_power_info`. It records capability flags such as memory type, PCIe Gen2 behavior, voltage controls, spread spectrum, clock gating, power gating, thermal protection, display gap handling, DC ODT, and ULPS. It also stores clock register snapshots, voltage tables, MVDD split data, memory ODT thresholds, boot and ACPI voltage data, response-time tuning values, SMC SRAM offsets, and an embedded `RV770_SMC_STATETABLE`.

Clock programming is represented by `struct rv770_clock_registers`, `struct rv730_clock_registers`, and `union r7xx_clock_registers`. The RV770 variant carries separate SPLL and MPLL AD/DQ fields, while the RV730 variant uses the RV730-style MPLL function-control registers. `struct vddc_table_entry` maps a voltage value to a table index plus high and low SMIO values.

Performance levels are represented by `struct rv7xx_pl`, containing engine clock, memory clock, VDDC, VDDCI, flags, and PCIe generation. `struct rv7xx_ps` groups high, medium, and low performance levels with a `dc_compatible` indicator.

The public API prototypes are grouped by ASIC family. RV730/RV710 helpers populate SCLK and MCLK SMC values, read clock registers, populate ACPI and initial SMC states, program memory timings and DC ODT, control power gating, and start or stop DPM. RV740 helpers perform similar clock and ACPI state population and expose memory clock spread-spectrum and divider utility helpers. RV770 helpers cover voltage value population, MVDD handling, sequence values, memory refresh calculation, SMC state population, voltage SMIO reading, memory type detection, SMC start, memory module indexing, VDDC limits, PCIe Gen2 status, ACPI power management, clock gating restoration, voltage and backbias controls, thermal protection, auto-throttle sources, timing parameter programming, firmware upload, SMC halt/resume, state switching, power-table parsing, UVD clock coordination, spread-spectrum discovery, and SMC soft-register writes.

Key constants include the default response/timing values (`RV770_RLP_DFLT`, `RV770_RMP_DFLT`, `RV770_LHP_DFLT`, `RV770_LMP_DFLT`, `RV770_VRC_DFLT`, `RV770_ASI_DFLT`, `RV770_HASI_DFLT`), clock-gating defaults, MVDD table indices and values, and default UVD VCLK/DCLK frequencies in 10 kHz units.

## Control Flow

This header defines the contracts used by the DPM implementation rather than executing control flow directly. The implied flow is: parse a power table into `rv7xx_power_info`, read baseline clock and voltage registers into the clock and voltage fields, populate SMC performance and state-table records from `rv7xx_ps` and `rv7xx_pl`, upload firmware and SMC tables, then drive runtime transitions through boot state, software state, forced performance level, UVD clock, and stop/start controls.

The family-specific split matters. RV730/RV710 and RV740 have their own SCLK/MCLK population functions because register layouts and memory PLL fields differ from RV770. Shared RV770-prefixed helpers provide common voltage, thermal, PCIe, firmware, and SMC state-control services.

## Dependencies

The header includes `radeon.h` for `struct radeon_device`, `struct radeon_ps`, `enum radeon_pcie_gen`, `enum radeon_dpm_auto_throttle_src`, and `enum radeon_dpm_forced_level`. It includes `rv770_smc.h` for SMC-facing data structures such as `RV770_SMC_STATETABLE`, `RV770_SMC_SWSTATE`, `RV770_SMC_SCLK_VALUE`, `RV7XX_SMC_MCLK_VALUE`, and `RV770_SMC_VOLTAGE_VALUE`.

It is coupled to the hardware register definitions in `rv770d.h` indirectly through the register images stored in the clock structures and through implementation code that programs those registers.

## Integration Points

The main integration point is the Radeon DPM code that stores a `struct rv7xx_power_info` in device-private power-management state and calls these prototypes during initialization, resume, power-state changes, and shutdown. The file also bridges driver policy structures (`struct radeon_ps`) to SMC firmware structures from `rv770_smc.h`.

The SMC integration is explicit through `rv770_upload_firmware`, `r7xx_start_smc`, `r7xx_stop_smc`, `rv770_halt_smc`, `rv770_resume_smc`, `rv770_set_sw_state`, `rv770_set_boot_state`, and `rv770_write_smc_soft_register`. Display and video integration appears in the default UVD clock constants and the UVD pre/post engine-clock transition hooks.

## Risks

The largest risk is layout drift between driver-side state and SMC firmware expectations. `rv7xx_power_info` caches SMC offsets and an embedded state table; incorrect offsets, table sizes, or populated performance levels can make firmware act on invalid data.

Voltage handling is sensitive. The header defines fixed-size voltage tables with `MAX_NO_VREG_STEPS` and two MVDD entries; callers must validate table counts, indices, SMIO masks, and split-frequency decisions before programming hardware. Family-specific clock register differences are another risk: using the RV770 MCLK layout for RV730-style hardware would populate the wrong fields.

Most APIs accept a raw `struct radeon_device *` and rely on implementation-side sequencing. Calling state-switch, voltage, clock, or SMC functions before firmware upload and state-table initialization can leave hardware in inconsistent power states.

## Test and Build Signals

A build signal is successful compilation of code including this header with `radeon.h` and `rv770_smc.h` available. Type compatibility is especially important for the SMC structures and Radeon DPM enums referenced in prototypes.

Runtime test signals would include successful DPM initialization, firmware upload, SMC start, boot-state and software-state transitions, forced performance-level changes, ACPI suspend/resume paths, UVD clock transitions, and thermal/auto-throttle behavior on RV770/RV740/RV730/RV710 hardware. Because this file is a header, direct unit tests are less useful than compile coverage and integration tests that exercise each family-specific implementation path.
