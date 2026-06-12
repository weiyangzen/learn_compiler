# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/hw_sequencer.h

## Purpose
`hw_sequencer.h` is the public hardware-sequencing contract for AMD DC display programming. It defines the high-level `hw_sequencer_funcs` vtable used by DC core to initialize hardware, apply display states, program pipes, manage bandwidth/power, configure links, update cursors/color/writeback, and coordinate SubVP/phantom-pipe flows. It also defines a generic block-sequence mechanism for batching hardware operations into ordered steps.

## Important APIs/data structures
The largest data surface is `struct hw_sequencer_funcs`, which groups callbacks for hardware release, eDP power, pipe programming, locks, timing, stream blank/unblank, bandwidth, info packets, cursors, color, VM, writeback, clocks, audio, link output, idle optimization, SubVP, ABM, MALL, power gating, and diagnostics.

`union block_sequence_params`, `enum block_sequence_func`, `struct block_sequence`, and `struct block_sequence_state` model deferred or accelerated hardware operations. The header declares many `hwss_*` executor functions taking `union block_sequence_params *` and many `hwss_add_*` helpers that append typed operations to a sequence. Parameter structs wrap the concrete hardware handles and values for each operation, such as HUBP surface config, DCCG DSC clock DTOs, DSC enable/config, DPP scaler/color operations, MPC blending, timing generator setup, ABM control, writeback, and cursor programming.

## Control flow
Normal control flow enters through `hw_sequencer_funcs` from DC state-commit paths: initialize or power hardware, prepare clocks/watermarks, lock pipes, program stream/plane resources, update front end/back end, then unlock and wait for pending work. Sequence-oriented flows instead append typed operations to `block_sequence_state`, store their parameters in the union, and later dispatch by `enum block_sequence_func` to the matching `hwss_*` executor.

## Dependencies
The header includes `dc_types.h`, `inc/clock_source.h`, timing generator, OPP, link encoder, `core_status.h`, shared HW types, and DSC definitions. It forward-declares many core and HW block structs to avoid including all implementation headers directly.

## Integration points
This file integrates with `core_types.h` through `pipe_ctx`, `dc_state`, `dc_dmub_cmd`, resource pools, clocks, and `MAX_HWSS_BLOCK_SEQUENCE_SIZE`. It is the common surface consumed by ASIC-specific HW sequencer implementations and by DC core code that calls only function pointers.

## Risks
Because this header centralizes a very large vtable and sequence enum, ABI drift between enum values, union members, executor functions, and `hwss_add_*` helpers is a high risk. Several declarations show duplicated or suspicious fields, such as repeated `test_pattern` in `opp_set_disp_pattern_generator_params`; compile coverage is needed to catch declaration skew. The block-sequence union also relies on callers populating the exact member corresponding to the enum value.

## Test/build signals
Build signals are C compilation of all ASIC-specific HWSS files that initialize `hw_sequencer_funcs`, dispatch `block_sequence_func`, and call every `hwss_add_*` helper. Runtime signals include successful modesets, plane updates, cursor updates, DSC enable/disable, writeback, SubVP transitions, ABM/backlight control, and absence of pipe underflow or stuck pending statuses during commit.
