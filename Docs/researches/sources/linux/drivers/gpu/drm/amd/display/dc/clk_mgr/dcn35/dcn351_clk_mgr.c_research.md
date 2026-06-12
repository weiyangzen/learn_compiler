# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn351_clk_mgr.c

## Purpose
This file provides the DCN 3.5.1-specific register map setup for the DCN35 clock manager, then delegates construction to the shared DCN35 implementation.

## Important APIs/Data Structures
- `clk_mgr_regs_dcn351`, `clk_mgr_shift_dcn351`, and `clk_mgr_mask_dcn351` define DCN351 register offsets, shifts, and masks for clock-manager operations.
- `dcn351_clk_mgr_construct()` preloads the DCN351 register/shift/mask tables into `clk_mgr->base`, then calls `dcn35_clk_mgr_construct()`.
- Register constants cover CLK PLL, DFS control/current counters, bypass/deep-sleep controls, SPLL SSC fields, and dentist display clock control.

## Control Flow
Construction is a thin wrapper. It installs the DCN351-specific register metadata before invoking the generic DCN35 constructor, allowing the shared constructor to use the correct offsets when reading boot clocks, VCO frequency, spread-spectrum state, and later clock registers.

## Dependencies
It includes `core_types.h` and `dcn35_clk_mgr.h`. It depends on the register-list macros `CLK_REG_LIST_DCN35()` and `CLK_COMMON_MASK_SH_LIST_DCN32()` made visible through the DCN35 clock-manager header and its included dependencies.

## Integration Points
ASIC resource setup should call this constructor for DCN_VERSION_3_51 parts. The shared DCN35 implementation recognizes DCN351 for DPM-table translation and IPS handling, while this file supplies the changed clock register offsets.

## Risks
The file exists because register offsets changed; using the base DCN35 map on DCN351 would read or write wrong registers. Conversely, any DCN351 offset drift must be reflected here. It defines no destructor and relies on the shared DCN35 destroy path.

## Test/Build Signals
Build success verifies the DCN35 register macros and shared constructor signature. Runtime signals include correct boot clock register snapshots, valid VCO and DPREFCLK handling, and absence of clock programming failures on DCN351 hardware.
