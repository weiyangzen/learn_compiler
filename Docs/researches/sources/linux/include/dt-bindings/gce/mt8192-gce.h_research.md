# Research: sources/linux/include/dt-bindings/gce/mt8192-gce.h

## Purpose
Defines MT8192 GCE/CMDQ binding constants. It names command priorities, GCE CPR capacity, subsystem address windows, display/media event IDs, and maximum hardware event count.

## Important APIs/Data Structures
Exports `CMDQ_NO_TIMEOUT`, `CMDQ_TIMEOUT_DEFAULT`, `CMDQ_THR_PRIO_*`, `GCE_CPR_COUNT`, `SUBSYS_*XXXX`, many `CMDQ_EVENT_*` values for display, MDP, camera, image, video, DSI, reset, underrun, and stream-done events, plus `CMDQ_MAX_HW_EVENT`.

## Control Flow
There is no executable flow. CMDQ clients use these constants in command sequences, and the GCE driver encodes event waits/clears and subsystem register accesses from the numeric IDs.

## Dependencies
No includes. It depends on MT8192 hardware event/subsystem tables and the GCE driver keeping the same definitions.

## Integration Points
Used by MT8192 display/media driver stacks to coordinate asynchronous hardware pipelines through the command queue engine.

## Risks
Events are SoC-specific and numerous; using a nearby but wrong stream-done or underrun event can cause subtle frame ordering bugs. `CMDQ_MAX_HW_EVENT` must bound the highest supported hardware event.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals include CMDQ tasks completing without timeouts and correct display/media event synchronization.
