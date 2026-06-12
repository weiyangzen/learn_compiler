# Research: sources/linux/drivers/gpu/drm/radeon/cypress_dpm.h

## Purpose

This header defines the private Evergreen/Cypress DPM data structures, constants, and function prototypes shared by `cypress_dpm.c` and related Radeon power-management code. It extends the RV770 DPM model with Evergreen-specific MC register tables, VDDCI handling, display/memory transition flags, and SMC table offsets.

## Important APIs/Data Structures

- `struct evergreen_mc_reg_entry` stores one memory-clock ceiling and the corresponding MC register data array.
- `struct evergreen_mc_reg_table` tracks valid MC register entries, valid-register flags, table entry count, and SMC MC register addresses.
- `struct evergreen_ulv_param` records whether ultra-low-voltage handling is supported and points at a power level.
- `struct evergreen_arb_registers` stores boot-time memory arbitration registers.
- `struct at` stores timing parameters named `rlp`, `rmp`, `lhp`, and `lmp`.
- `struct evergreen_power_info` embeds `struct rv7xx_power_info` as its first field, then adds Evergreen flags, voltage tables, MC register table state, boot arbitration data, SMC offsets, and current/requested power-state caches.
- Function prototypes expose SMC conversion/upload, voltage construction, memory timing, PCIe notification, spread spectrum, display-gap, SCLK/MCLK control, Gen2 advertising, and memory-clock helper routines.

## Control Flow

There is no executable control flow in the header. Its layout enables implementation code to treat `struct evergreen_power_info` as an RV770-compatible DPM object because `rv7xx` is the first member. Callers allocate and initialize the Evergreen structure, then access the embedded RV770 portion through helper casts while preserving Evergreen-only fields for Cypress paths.

The prototypes describe the major Cypress DPM phases: construct tables, populate initial/ACPI/driver SMC states, upload state and MC timing data, notify PCIe changes around state transitions, and toggle hardware controls.

## Dependencies

- Includes `rv770_dpm.h` for base RV770 DPM data structures, power levels, and constants.
- Includes `evergreen_smc.h` for Evergreen SMC MC-register array sizes and SMC table structures.
- Uses Radeon core types declared elsewhere, including `struct radeon_device`, `struct radeon_ps`, `struct rv7xx_pl`, `struct rv7xx_ps`, and AtomBIOS voltage table types.
- Relies on maximum sizes such as `SMC_EVERGREEN_MC_REGISTER_ARRAY_SIZE`, `MAX_AC_TIMING_ENTRIES`, and SMC state-table types from included headers.

## Integration Points

- Consumed by `cypress_dpm.c` as its private contract.
- Exposes Cypress helpers to sibling DPM implementations that may share Evergreen memory-clock, voltage, or SMC table logic.
- Bridges generic Radeon DPM state (`struct radeon_ps`) to RV770/Evergreen SMC firmware structures.
- The embedded-first-field layout is an integration contract with helpers that expect an RV770 private structure.

## Risks

- Reordering `struct evergreen_power_info` so `rv7xx` is not first would break code that casts Evergreen private data to RV770 private data.
- Table size constants must match the firmware ABI. Increasing data without corresponding SMC layout support can overflow SRAM copies or corrupt adjacent SMC fields.
- Boolean flags are hardware capability gates. Misinitializing fields such as `dynamic_ac_timing`, `vddci_control`, `memory_transition`, or `pcie_performance_request_registered` changes register programming behavior.
- The prototypes expose low-level hardware sequencing helpers; callers must preserve the expected ordering around SMC halt/resume and display/vblank changes.

## Test/Build Signals

- Build signal: this header should compile anywhere the included RV770 and Evergreen SMC headers provide the referenced types.
- ABI signal: `struct evergreen_power_info` consumers must agree on field offsets, especially the first-member `rv7xx` embedding and SMC offset fields.
- Integration signal: Cypress DPM build failures usually indicate mismatched helper prototypes, missing SMC struct definitions, or divergent register table sizes.
