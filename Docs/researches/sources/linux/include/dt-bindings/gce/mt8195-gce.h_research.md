# Research: sources/linux/include/dt-bindings/gce/mt8195-gce.h

## Purpose
Defines MT8195 GCE/CMDQ binding constants. It covers default timeout, priority levels, CPR/GPR resources, subsystem address selectors, and a large event space for raw camera, image, display, video, WPE, DP, and output-pin events.

## Important APIs/Data Structures
Exports `CMDQ_NO_TIMEOUT`, `CMDQ_TIMEOUT_DEFAULT`, `CMDQ_THR_PRIO_*`, `GCE_CPR_COUNT`, `GCE_GPR_R*`, `SUBSYS_*XXXX`, hundreds of `CMDQ_EVENT_*` IDs, and `CMDQ_MAX_HW_EVENT`.

## Control Flow
No functions execute. Media/display clients choose these constants in CMDQ command descriptions; the MT8195 GCE driver turns them into event waits, clears, token operations, and subsystem register writes.

## Dependencies
No includes. It depends on MT8195 GCE firmware/hardware event numbering and subsystem tables matching the Linux provider.

## Integration Points
Used by MT8195 camera, imaging, video codec, display, DisplayPort, and WPE pipelines that offload synchronization to CMDQ.

## Risks
The event list is very large and sparse, so wrong constants can produce long command-queue timeouts or misordered frame processing. Similar event families for multiple raw/image/video instances make copy/paste errors likely. `CMDQ_MAX_HW_EVENT` must track the highest event ID.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals are GCE task completion, no timeout on frame-done waits, and expected display/camera/video synchronization events firing.
