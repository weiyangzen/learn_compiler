# Research: sources/linux/drivers/gpu/drm/radeon/ni_dpm.h

## Purpose

`ni_dpm.h` defines Northern Islands DPM-private data structures, constants, and helper prototypes shared by NI DPM implementation and related Radeon code. It bridges inherited Cypress/BTC/SMC structures with NI-specific clock registers, memory-controller register tables, CAC weights, power state storage, and SMC scratch tables.

## Important APIs/Data Structures

- `struct ni_clock_registers` snapshots SPLL, MPLL, MCLK power-management, DLL, and spread-spectrum registers used to derive SMC clock states.
- `struct ni_mc_reg_entry` and `struct ni_mc_reg_table` store VBIOS memory-controller timing register values and SMC address mappings.
- `enum ni_dc_cac_level` indexes display-controller CAC levels.
- `struct ni_leakage_coeffients`, `struct ni_cac_data`, and `struct ni_cac_weights` model leakage calculation inputs, CAC runtime state, per-block hardware weights, PCIe/DC CAC tables, and power-containment defaults.
- `struct ni_ps` stores NI performance levels and DC compatibility for a Radeon power state.
- `struct ni_power_info` embeds `struct evergreen_power_info` first, then adds NI clock snapshots, MC tables, feature flags, SMC firmware offsets, CAC state, current/requested NI states, and scratch SMC table buffers.
- Constants define MC register table slots, SMC arbitration state indices, DPM2 pulse/limit defaults, and SQ ramping fields.
- Prototypes expose arbitration switching, current/requested state updates, UVD clock sequencing, vblank switching checks, and accessors.

## Control Flow

The header has no executable flow, but it defines the layout used by `ni_dpm.c` control paths. `ni_dpm_init()` allocates `struct ni_power_info`; state parsing allocates `struct ni_ps`; DPM enable fills SMC offsets and tables; state switching updates `current_ps` and `requested_ps`; memory timing uses the MC register table constants; CAC setup consumes the weight and leakage structures.

## Dependencies

It includes `cypress_dpm.h`, `btc_dpm.h`, and `nislands_smc.h`, so it depends on inherited Evergreen/RV7xx/BTC power-management structures and SMC table definitions. It also relies on Radeon core declarations such as `struct radeon_device`, `struct radeon_ps`, and `struct rv7xx_pl` being available through included headers.

## Integration Points

- Consumed directly by `ni_dpm.c`.
- `struct ni_power_info` is stored in `rdev->pm.dpm.priv`, while its first-member `evergreen_power_info` lets inherited helper accessors treat the same allocation as the parent type.
- Prototypes are used by ASIC DPM callback wiring and by code that needs UVD clock sequencing or vblank switching checks.
- SMC table types connect NI DPM state construction to the SMC firmware contract.

## Risks

- The comment `must be first!` on `struct ni_power_info.eg` is a layout contract; moving it would break inherited accessor casting.
- Array sizes must match SMC firmware limits, especially performance levels and MC register arrays.
- CAC structure fields encode hardware register programming assumptions; wrong values can alter power containment and leakage behavior.
- Typo in `ni_leakage_coeffients` is part of the API spelling and should not be casually corrected without updating all users.

## Test/Build Signals

- Compile success verifies structure names, SMC types, and helper prototypes line up with `ni_dpm.c` and included DPM headers.
- Runtime DPM init and enable exercise most fields through allocation, SMC table upload, MC table conversion, CAC programming, and state switching.
