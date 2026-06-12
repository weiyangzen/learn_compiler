# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.c

## Purpose

This file constructs the DCN35 hardware sequencer by binding inherited DCN helpers and DCN35-specific functions into the public and private hardware sequencer callback tables.

## Important APIs and Data Structures

- `static const struct hw_sequencer_funcs dcn35_funcs` defines public callbacks for init, boot power-down, context application, plane/stream operations, bandwidth, DRR/static screen, cursor offload, writeback, link output, low-power state, power gating, root-clock control, and hardware release.
- `static const struct hwseq_private_funcs dcn35_private_funcs` defines private callbacks for pipe init, transfer functions, plane disable, root-clock gating, ODM, MCM LUTs, HPO control, DCCG values, FIFO resync, DP divider policy, DSC PG status, plane enable, and pipe update waits.
- `dcn35_hw_sequencer_construct(struct dc *dc)` assigns those tables into `dc->hwss` and `dc->hwseq->funcs`.

## Control Flow

Construction is a simple table copy. The table composition is the important behavior: DCN35 uses DCN35-specific functions for initialization, power down on boot, bandwidth prepare/optimize, DRR/static/long-vblank timing, idle power optimizations, power gating, root-clock control, cursor offload, link disable, init pipes, plane disable, and ODM. It reuses DCN32 for unblanking, color transfer functions, MCM LUTs, DCCG divider calculation, pixel-rate divider calculation, and DSC PG status. It reuses older DCN/DCE callbacks for many stable operations such as plane address updates, stream enable/disable, audio, backlight, writeback, VM/system context, and cursor position/attribute.

## Dependencies

The file includes DCE110, DCN10, DCN20, DCN21, DCN30, DCN301, DCN31, DCN314, DCN32, and DCN35 sequencer headers. It depends on all referenced functions having callback-compatible signatures.

## Integration Points

- Called during DCN35 Display Core construction to activate the correct sequencer implementation.
- Exposes DCN35 power-gating and root-clock behavior to higher-level bandwidth transitions.
- Exposes DCN35 cursor offload callbacks to cursor update paths.
- Acts as the template for DCN351, which mostly reuses this table with targeted overrides.

## Risks

- Because the public and private callback tables mix many hardware generations, a wrong inherited callback can miss DCN35-specific requirements.
- `interdependent_update_lock` uses `dcn10_lock_all_pipes` rather than DCN32's SubVP-aware lock, so behavior differs intentionally from DCN32 and should be reviewed for SubVP interactions.
- The public `.enable_plane` is set to `dcn20_enable_plane`, while private `.enable_plane` is set to `dcn35_enable_plane`; callers must use the intended table.
- Commented TODO entries for `plane_atomic_disable` and `hubp_pg_control` indicate known implementation uncertainty.

## Test and Build Signals

- Build validates callback signatures and symbol resolution across all included generations.
- Runtime testing should verify DCN35 boot, mode set, pipe reset, power gating, bandwidth optimize/prepare, root-clock optimization, cursor offload, DSC/ODM, eDP idle optimization, and link disable behavior.
- Table inspection or targeted logging can confirm that DCN35-specific callbacks are installed where expected.
