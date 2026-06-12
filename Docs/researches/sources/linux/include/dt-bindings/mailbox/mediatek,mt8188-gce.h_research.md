# Research: sources/linux/include/dt-bindings/mailbox/mediatek,mt8188-gce.h

## Purpose
This header is the large MT8188 Global Command Engine binding map for command-queue priorities, register subsystems, hardware events, and synchronization tokens.

## Important APIs/Data Structures
It exports 954 macros: `CMDQ_THR_PRIO_*` priority levels, `SUBSYS_*` register address windows, roughly 798 `CMDQ_EVENT_*` hardware event IDs, and roughly 120 `CMDQ_SYNC_*` tokens/resources. Representative symbols are `CMDQ_THR_PRIO_LOWEST`, `CMDQ_THR_PRIO_1`, `CMDQ_THR_PRIO_2`, `CMDQ_THR_PRIO_3`, `CMDQ_THR_PRIO_4`, `CMDQ_THR_PRIO_5`, `CMDQ_THR_PRIO_6`, `CMDQ_THR_PRIO_HIGHEST`, `CMDQ_SYNC_RESOURCE_WROT0`, `CMDQ_SYNC_RESOURCE_WROT1`, `CMDQ_SYNC_TOKEN_DISP_VA_START`, `CMDQ_SYNC_TOKEN_DISP_VA_END`, among 954 exported constants/macros.

## Control Flow
The header has no runtime branches. Device-tree preprocessing expands these names into mailbox specifier cells; at probe time the mailbox controller driver parses those cells and client drivers request channels using the resulting IDs.

## Dependencies
It has no include dependencies; all values are SoC-specific command-queue binding cells.

## Integration Points
MT8188 display, media, image, video, and related DTS nodes use these IDs in mailbox/CMDQ properties so client drivers can wait for hardware events and coordinate GCE command packets.

## Risks
The event and token IDs are hardware ABI. Off-by-one edits or copying IDs from another MediaTek SoC can make command queues wait on the wrong event, signal the wrong synchronization token, or access the wrong subsystem window.

## Test/Build Signals
Useful build signals are dtc preprocessing and `make dtbs_check` for SoC/board DTS files that include this header. Runtime signals are mailbox controller probe success, successful channel requests by client drivers, and observed interprocessor or command-queue notifications under real workload.
