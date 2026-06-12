# Research: sources/linux/include/dt-bindings/gce/mt8183-gce.h

## Purpose
Defines MT8183 GCE/CMDQ binding constants. It covers timeout, priority, subsystem address selectors, and hardware events for display, MDP, camera, image processing, video, and IPU blocks.

## Important APIs/Data Structures
Exports `CMDQ_NO_TIMEOUT`, priority constants, `SUBSYS_*XXXX` selectors, and `CMDQ_EVENT_*` IDs for display SOF/EOF, mutex, MDP WROT/RDMA, ISP/camera/SENINF, VENC/JPEG, and IPU completion events.

## Control Flow
No code executes. Device-tree/CMDQ clients use constants in command descriptors; the MT8183 GCE driver programs waits, clears, and register writes using the numeric event and subsystem IDs.

## Dependencies
No includes. It depends on MT8183 GCE hardware event tables and subsystem mapping in the driver.

## Integration Points
Used by MediaTek display/media pipelines that rely on CMDQ for synchronized register programming and event-driven task completion.

## Risks
The event numbers are sparse and SoC-specific. A wrong event ID can cause command queue timeouts, missed frame synchronization, or incorrect image-processing sequencing.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals are CMDQ tasks completing without timeout and media/display pipelines receiving expected frame-done events.
