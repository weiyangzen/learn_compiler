# Research: sources/linux/include/dt-bindings/gce/mediatek,mt6795-gce.h

## Purpose
Defines MediaTek MT6795 GCE/CMDQ binding IDs. The header names command-queue priorities, subsystem address-window selectors, and hardware event IDs for display, camera/ISP, JPEG, and synchronization paths.

## Important APIs/Data Structures
Exports `CMDQ_THR_PRIO_*` priority values, `SUBSYS_*XXXX` address translation selectors, and many `CMDQ_EVENT_*` IDs including display SOF/EOF, mutex stream EOF, RDMA underrun, ISP pass completion, CAMSV/SENINF events, and JPEG encode/decode completion.

## Control Flow
No code executes. DTS or CMDQ client descriptions use event/subsystem constants; the GCE driver translates them into command packets that wait on, clear, or address the corresponding hardware signals.

## Dependencies
No includes. It depends on MT6795 GCE hardware event numbering and subsystem tables matching the driver.

## Integration Points
Used by MT6795 display/media clients that offload register programming or synchronization to the command queue engine.

## Risks
Event IDs are hardware-specific and not portable across MediaTek SoCs. Selecting a wrong event can deadlock command queues waiting for a signal that never arrives, or synchronize against the wrong pipeline stage.

## Test/Build Signals
Build signals are DTS/preprocessor success. Runtime signals are CMDQ task completion, absence of timeout waiting on events, and correct display/camera/JPEG synchronization.
