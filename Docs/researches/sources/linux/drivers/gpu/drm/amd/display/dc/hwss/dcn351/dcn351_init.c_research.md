# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.c

## Purpose

This file constructs the DCN351 hardware sequencer. It is largely a DCN35-derived callback table with DCN351-specific power-gating block calculation and power up/down overrides.

## Important APIs and Data Structures

- `static const struct hw_sequencer_funcs dcn351_funcs` defines public DCN351 hardware sequencing callbacks.
- `static const struct hwseq_private_funcs dcn351_private_funcs` defines private DCN351 callbacks.
- `dcn351_hw_sequencer_construct(struct dc *dc)` assigns those tables into `dc->hwss` and `dc->hwseq->funcs`.
- DCN351-specific entries are `dcn351_calc_blocks_to_gate()`, `dcn351_calc_blocks_to_ungate()`, `dcn351_hw_block_power_up()`, and `dcn351_hw_block_power_down()`.

## Control Flow

Construction is direct table assignment. Most public flow reuses DCN35 behavior for init, boot power-down, bandwidth prepare/optimize, DRR/static-screen/long-vblank timing, idle power optimization, root-clock control, HPO setup, and plane/link behavior. It reuses DCN32 for unblanking, link disable, transfer functions, MCM LUTs, DCCG values, pixel-rate divider calculation, and DSC PG status. DCN351 overrides the block power selection and block power sequence callbacks.

Private flow similarly reuses DCN35 pipe init, plane atomic disable, root-clock controls, ODM update, HPO setup, DP divider policy, and enable-plane logic, plus DCN32 color/LUT helpers.

## Dependencies

The file includes DCE110, DCN10, DCN20, DCN21, DCN30, DCN301, DCN31, DCN32, DCN35, and DCN351 sequencer headers. It requires all referenced function symbols and callback signatures from those generations.

## Integration Points

- Called by DCN351 resource construction code to install DCN351 sequencer behavior.
- Uses `dcn351_hwseq.c` only for targeted PG overrides.
- Depends on DCN35 implementation for the majority of runtime behavior, making DCN351 a thin variant layer.
- The table selection determines how higher-level Display Core commit, bandwidth, link, cursor, power, and plane operations behave on DCN351 hardware.

## Risks

- Because DCN351 reuses DCN35 broadly, any DCN35 behavior that is not valid for DCN351 must be explicitly overridden here; missing overrides are high-impact.
- The public `.disable_link_output` uses `dcn32_disable_link_output`, while DCN35 uses `dcn35_disable_link_output`; this appears intentional but should be validated for DCN351 PHY/SYMCLK behavior.
- `hardware_release` and cursor offload callbacks present in DCN35 are not installed in the inspected DCN351 public table, so callers must tolerate absence or DCN351 may lack those behaviors.
- As with DCN35, commented TODOs around plane atomic disable and HUBP PG suggest areas needing caution.

## Test and Build Signals

- Build should catch callback signature mismatches across reused generations and unresolved DCN351 PG override symbols.
- Runtime testing should compare DCN351 against DCN35 behavior for common mode sets while specifically validating DCN351 PG sequencing, link disable behavior, bandwidth prepare/optimize, DSC/ODM, and eDP idle optimization.
- Table inspection can verify DCN351-specific PG callbacks are active and inherited callbacks are expected.
