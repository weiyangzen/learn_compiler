# Research: sources/linux/include/dt-bindings/gce/mt8173-gce.h

## Purpose
Defines MediaTek MT8173 GCE/CMDQ constants for display command queues. It provides priority values, subsystem address selectors, and display event IDs.

## Important APIs/Data Structures
Exports `CMDQ_THR_PRIO_LOWEST`, `CMDQ_THR_PRIO_HIGHEST`, `SUBSYS_1400XXXX` through `SUBSYS_1402XXXX`, and `CMDQ_EVENT_*` IDs for OVL/RDMA/WDMA start/end, mutex stream EOF, and RDMA underrun events.

## Control Flow
No executable flow. GCE clients include these constants in command queue descriptions, and the GCE driver emits wait/clear/address operations against the numbered event or subsystem.

## Dependencies
No includes. It depends on MT8173 CMDQ event numbering and subsystem selector hardware.

## Integration Points
Integrated by MT8173 display pipeline users of the MediaTek GCE framework, especially display synchronization around overlay, read DMA, write DMA, and mutex completion.

## Risks
The event set is SoC-specific. Waiting on the wrong SOF/EOF or underrun event can hang display command submission or mask pipeline problems.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals are successful CMDQ task completion and display updates without command-queue timeouts.
