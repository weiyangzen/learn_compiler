# Research: sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.h

## Purpose

This header defines the Van Gogh/DCN301 SMU display-clock interface, firmware table layouts, and public SMU helper prototypes.

## Important APIs/Data Structures

- `SMU13_DRIVER_IF_VERSION`, `TABLE_WATERMARKS`, and `TABLE_DPMCLOCKS` identify the firmware contract.
- `struct vg_dpm_clocks` describes SMU-provided DPM clock levels, DF p-states, voltage levels, and enabled level counts.
- `struct watermarks`/`Watermarks_t` define the watermark table sent to SMU.
- `struct smu_dpm_clks` pairs a DPM table pointer with a GPU memory address.
- `union display_idle_optimization_u` packs idle optimization flags.
- Function prototypes expose SMU version, clock setters, idle optimization, PHY powerdown, PME, DRAM address, and table transfer operations.

## Control Flow

The header has no executable flow. The clock manager allocates GPU-visible instances of these table structures, passes their addresses through the declared SMU helpers, and then either reads DPM contents or transfers filled watermark rows.

## Dependencies

The header depends on fixed-width integer types and `union large_integer` being available through including context. The implementation is `dcn301_smu.c`, and the main consumer is `vg_clk_mgr.c`.

## Integration Points

This file is the shared contract between Van Gogh clock-manager policy, SMU mailbox helpers, and PMFW table parsing. It also provides the idle optimization bit layout used for low-power transitions.

## Risks

The header copies PMFW structures locally, so firmware ABI drift can corrupt DPM parsing or watermark transfer. Level-count bounds must be checked by users before indexing fixed arrays. Table address fields depend on correct GPU memory allocation and address splitting.

## Test/Build Signals

Build signals include successful compilation of `dcn301_smu.c` and `vg_clk_mgr.c` against these structures. Runtime signals include valid DPM table contents after SMU transfer, accepted watermark tables, and correct idle optimization behavior.
