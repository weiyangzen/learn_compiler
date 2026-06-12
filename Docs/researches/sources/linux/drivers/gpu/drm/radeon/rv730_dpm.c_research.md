# Research: sources/linux/drivers/gpu/drm/radeon/rv730_dpm.c

## Purpose
This file supplies RV730/RV710-specific helpers used by the shared RV7xx DPM implementation. It packs SCLK and MCLK register values into SMC power-state tables, snapshots clock registers, constructs initial and ACPI SMC states, programs memory timing banks, starts/stops DPM, and handles DC ODT values.

## Important APIs/Data Structures
Important entry points include `rv730_populate_sclk_value`, `rv730_populate_mclk_value`, `rv730_read_clock_registers`, `rv730_populate_smc_acpi_state`, `rv730_populate_smc_initial_state`, `rv730_program_memory_timing_parameters`, `rv730_start_dpm`, `rv730_stop_dpm`, `rv730_program_dcodt`, and `rv730_get_odt_values`. The file writes fields in `RV770_SMC_SCLK_VALUE`, `LPRV7XX_SMC_MCLK_VALUE`, and `RV770_SMC_STATETABLE`, using `struct rv7xx_power_info` clock-register snapshots under `pi->clk_regs.rv730`.

## Control Flow
Clock population asks ATOM BIOS for PLL dividers, computes feedback/post/reference divider values, optionally computes spread-spectrum values, and stores big-endian register images for the SMC. ACPI-state construction copies the initial state, clears DC permission, chooses ACPI or minimum VDDC, forces low-power/bypass/reset clock programming, zeros MCLK/SCLK values, and duplicates level zero into levels one and two. Initial-state construction mirrors boot register snapshots and boot low clocks into all three SMC levels. Memory timing programming writes refresh rates and captures DRAM timings for high, medium, and low states using ATOM timing calls.

## Dependencies
The file depends on `rv730d.h` register definitions, shared RV7xx DPM types and helpers from `rv770.h` and `rv770_dpm.h`, R600 DPM constants, ATOM BIOS PLL/timing/spread-spectrum helpers, and Radeon register access macros.

## Integration Points
`rv770_dpm.c` dispatches to these helpers when `rdev->family` is `CHIP_RV730` or `CHIP_RV710`. The SMC table produced here is uploaded by the RV770 DPM path, and start/stop are called instead of the generic RV770 versions for these chips. DC ODT routines are used by RV770 DPM before and after state switches when mobility ODT thresholds require pad changes.

## Risks
PLL divider and spread-spectrum calculations are sensitive to BIOS data and integer truncation. The MCLK spread-spectrum path assigns a `CLK_V` value into `mpll_ss` rather than `mpll_ss2`, which is suspicious and should be checked against hardware documentation. ACPI state programming intentionally resets or bypasses PLLs, so ordering errors can leave clocks unusable. ODT programming rewrites low byte pad-control fields and depends on cached boot values.

## Test/Build Signals
Compile coverage should include RV730/RV710 DPM support. Runtime signals include successful SMC table upload via the RV770 DPM flow, stable transitions across low/medium/high levels, correct ACPI low-power entry, memory timing registers updated for all three power modes, and no display or memory instability during DC ODT changes.
