# Research: sources/linux/include/dt-bindings/gce/mt8186-gce.h

## Purpose
Defines MT8186 GCE/CMDQ constants for command queue priority, CPR/GPR resources, subsystem address selectors, hardware event IDs, sync tokens, and event limit values.

## Important APIs/Data Structures
Exports `CMDQ_NO_TIMEOUT`, `CMDQ_TIMEOUT_DEFAULT`, `CMDQ_THR_PRIO_*`, `GCE_CPR_COUNT`, `GCE_GPR_R*`, `SUBSYS_*XXXX`, many `CMDQ_EVENT_*` IDs for display/MDP/camera/video paths, `CMDQ_SYNC_TOKEN_*`, `CMDQ_TOKEN_GPR_TIMER_R*`, and `CMDQ_EVENT_MAX`.

## Control Flow
No executable flow. CMDQ clients feed these IDs to the GCE framework, which constructs command buffers that wait for events, use sync tokens, access subsystem windows, and allocate GPR/CPR resources.

## Dependencies
No includes. It depends on MT8186 GCE hardware definitions and the driver enforcing resource/event ranges consistently.

## Integration Points
Integrated by MT8186 display and media components using MediaTek CMDQ for synchronized register writes and frame/event ordering.

## Risks
Resource and event IDs occupy different conceptual namespaces. Confusing sync tokens with hardware events or using MT8186 constants on another SoC can produce command queue hangs. `CMDQ_EVENT_MAX` bounds must stay consistent with the hardware.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals are GCE command completion, no event timeout, correct GPR/timer token use, and media/display frame completion events.
