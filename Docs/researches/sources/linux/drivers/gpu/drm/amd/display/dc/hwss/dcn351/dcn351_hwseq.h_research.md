# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_hwseq.h

## Purpose

This header declares the DCN351-specific hardware sequencer overrides for power-gating block calculation and block power sequencing.

## Important APIs and Data Structures

- `dcn351_calc_blocks_to_gate(struct dc *dc, struct dc_state *context, struct pg_block_update *update_state)` computes DCN351 gate candidates.
- `dcn351_calc_blocks_to_ungate(struct dc *dc, struct dc_state *context, struct pg_block_update *update_state)` computes DCN351 ungate candidates.
- `dcn351_hw_block_power_up(struct dc *dc, struct pg_block_update *update_state)` applies DCN351 power-up sequencing.
- `dcn351_hw_block_power_down(struct dc *dc, struct pg_block_update *update_state)` applies DCN351 power-down sequencing.
- It includes `hw_sequencer_private.h` for `struct dc`, `struct dc_state`, and `struct pg_block_update`.

## Control Flow

The header has no executable flow. It exposes DCN351 overrides so `dcn351_init.c` can place them into the `hw_sequencer_funcs` table.

## Dependencies

The declarations depend on private hardware sequencer types and the `pg_block_update` contract shared with DCN35 power-gating code.

## Integration Points

- `dcn351_hwseq.c` implements the declared functions.
- `dcn351_init.c` wires them into DCN351 public callbacks for `calc_blocks_to_gate`, `calc_blocks_to_ungate`, `hw_block_power_up`, and `hw_block_power_down`.
- The functions call or complement DCN35 behavior.

## Risks

- Any signature change must be reflected in `dcn351_init.c` callback assignments.
- Since these functions override DCN35 power sequencing, incorrect declarations or missing implementations can break DCN351 build/link or leave DCN351 using unsuitable base behavior.

## Test and Build Signals

- Compile/link validation should catch unresolved DCN351 symbols or callback signature mismatches.
- Runtime signal is that DCN351 power transitions invoke these overrides instead of DCN35 base power up/down functions.
