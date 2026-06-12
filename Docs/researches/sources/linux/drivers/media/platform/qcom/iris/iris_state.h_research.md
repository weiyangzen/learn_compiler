# Research: sources/linux/drivers/media/platform/qcom/iris/iris_state.h

## Purpose
This header defines the core and instance state models for Iris and declares the state-machine APIs.

## Important APIs/data structures
It defines `enum iris_core_state`, `enum iris_inst_state`, and `enum iris_inst_sub_state`. The sub-state bitfield includes first input-port source change, DRC, DRC last, drain, drain last, input pause, output pause, and resource-loaded markers.

## Control flow
The header contains state diagrams in comments, but no executable code. The declared APIs implement guarded transitions and command admission in `iris_state.c`.

## Dependencies
It forward-declares `struct iris_inst` and uses `BIT()` and V4L2 command values indirectly through implementation callers.

## Integration points
Instance state is used by vb2 streaming, decoder/encoder command handling, HFI responses, close paths, and wait/timeout logic.

## Risks
Because sub-states are bit flags, callers must avoid setting contradictory combinations. The maximum sub-state mask assumes eight bits; adding a new bit requires updating `IRIS_INST_SUB_STATES` and transition policy.

## Test/build signals
Build coverage catches enum name changes. Runtime validation should cover every documented state diagram edge, error-state behavior, and DRC/drain sub-state clearing after START commands.
