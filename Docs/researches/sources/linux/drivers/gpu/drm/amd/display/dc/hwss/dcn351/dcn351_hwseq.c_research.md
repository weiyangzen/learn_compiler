# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.c

## Purpose

This file implements DCN351-specific power-gating refinements on top of DCN35 hardware sequencer behavior. It delegates general block-selection logic to DCN35, then adjusts HUBP/DPP gating continuity and applies a DCN351 ONO power sequence for DSC, HUBP/DPP, and plane/OTG domains.

## Important APIs and Data Structures

- `dcn351_calc_blocks_to_gate()` calls `dcn35_calc_blocks_to_gate()` and then prevents gating of lower-index HUBP/DPP blocks once a higher-index block must remain powered.
- `dcn351_calc_blocks_to_ungate()` calls `dcn35_calc_blocks_to_ungate()` and then forces lower-index HUBP/DPP blocks to ungate when a higher-index block needs ungating.
- `dcn351_hw_block_power_down()` powers down requested DSC blocks and HUBP/DPP pairs from high index to low index, then controls the plane/OTG domain through `plane_otg_pg_control(false)`.
- `dcn351_hw_block_power_up()` powers up the plane/OTG domain first, then powers HUBP/DPP and DSC blocks from low index to high index.
- Core data structures are `struct dc`, `struct dc_state`, `struct pg_block_update`, `struct pg_cntl`, and `dc->res_pool` resource counts/function tables.

## Control Flow

The gate calculation begins with DCN35's full analysis. DCN351 then scans from the highest pipe index downward. For gating, when it finds the highest HUBP/DPP pair that must remain on, it clears gating for all lower indexes. For ungating, when it finds the highest HUBP/DPP pair that must turn on, it marks all lower indexes for ungating. This enforces contiguous lower-index power state behavior.

The power-down sequence checks for `pg_cntl` and `debug.ignore_pg`, then descends over pipe indexes. For each index it gates DSC if requested, then gates HUBP/DPP if both are requested. HPO, DCHUBBUB, and DCCG/DIO/DCIO domains are intentionally skipped or left to firmware/timer flows. Plane/OTG domain control is performed after pipe resources.

The power-up sequence checks the same guards, powers plane/OTG on, then ascends over pipe indexes to ungate HUBP/DPP pairs and DSC blocks. Skipped domains remain documented as always-on or firmware-controlled.

## Dependencies

This file includes `core_types.h`, `resource.h`, `dcn351_hwseq.h`, and `dcn35/dcn35_hwseq.h`. It depends on DCN35's block-selection functions, `pg_cntl` function pointers for DSC, HUBP/DPP, and plane/OTG power control, and resource pool counts for pipe iteration.

## Integration Points

- `dcn351_init.c` installs these functions as DCN351 overrides for block calculation and hardware block power up/down.
- DCN35 remains the base implementation for initialization, bandwidth flow, root-clock control, pipe init, plane handling, ODM, and other operations.
- Firmware and platform PM own skipped domains noted in the ONO comments.

## Risks

- The contiguous gating adjustments are hardware-policy specific; removing them can create invalid lower/higher domain combinations.
- The code requires both HUBP and DPP update flags before controlling a HUBP/DPP pair; partial state could leave a resource powered unexpectedly.
- Power sequencing is order-sensitive and differs from DCN35's non-sequential path.
- `pg_cntl` callbacks are optional, so missing functions silently skip portions of power control.

## Test and Build Signals

- Build should confirm DCN351 symbols link and callback assignments in `dcn351_init.c` resolve.
- Runtime validation should inspect PG debug/status logs during bandwidth prepare/optimize and boot power transitions.
- Scenarios should cover enabling and disabling displays on nonzero pipe indexes, DSC use on each instance, and transitions that require only higher-index resources to verify contiguous lower-index handling.
