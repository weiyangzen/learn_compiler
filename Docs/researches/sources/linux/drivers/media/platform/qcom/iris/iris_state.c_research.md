# Research: sources/linux/drivers/media/platform/qcom/iris/iris_state.c

## Purpose
This file implements the Iris instance state machine and sub-state transitions for stream-on/off, dynamic resolution change, drain, pause, and command gating.

## Important APIs/data structures
Exported functions include `iris_inst_change_state()`, `iris_inst_state_change_streamon()`, `iris_inst_state_change_streamoff()`, `iris_inst_change_sub_state()`, `iris_inst_sub_state_change_drc()`, `iris_inst_sub_state_change_drain_last()`, `iris_inst_sub_state_change_drc_last()`, `iris_inst_sub_state_change_pause()`, `iris_drc_pending()`, `iris_drain_pending()`, and `iris_allow_cmd()`.

## Control flow
State changes are validated by `iris_allow_inst_state_change()` unless moving to error. Stream-on/off helpers derive the next state from V4L2 plane type. Sub-state changes validate bit masks, prevent overlapping clear/set bits, and restrict allowed sub-states based on current instance state. Command gating permits START only after DRC/drain last-buffer state and STOP only when source streaming and not already draining.

## Dependencies
It depends on V4L2 mem2mem queue access and `iris_instance.h` state fields.

## Integration points
`iris_vb2.c` changes stream states. Decoder and encoder command handlers in `iris_vidc.c` call `iris_allow_cmd()` and then codec-specific start/stop functions. HFI response paths elsewhere set DRC/drain sub-states.

## Risks
Invalid transitions return `-EINVAL`, while error state absorbs further state changes. Incorrect sub-state sequencing can block V4L2 start/stop commands or leave queues paused.

## Test/build signals
Unit-like state-transition tests would be valuable. Runtime signals include stream-on/off in both plane orders, drain EOS handling, dynamic resolution change, repeated START/STOP rejection, and error recovery.
