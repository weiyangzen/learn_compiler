# Research: sources/linux/drivers/remoteproc/omap_remoteproc.h

## Purpose
This header defines OMAP remoteproc mailbox control messages shared between the OMAP remoteproc driver and firmware expectations. The values encode readiness, virtqueue notification, crash, echo, abort, and suspend/resume-related mailbox events.

## Important APIs/data structures
`enum omap_rp_mbox_messages` assigns high numeric values beginning at `0xFFFFFF00` for out-of-band mailbox messages. Important entries include `RP_MBOX_READY`, `RP_MBOX_PENDING_MSG`, `RP_MBOX_CRASH`, `RP_MBOX_ECHO_REQUEST`, `RP_MBOX_ECHO_REPLY`, `RP_MBOX_ABORT_REQUEST`, `RP_MBOX_SUSPEND_AUTO`, `RP_MBOX_SUSPEND_SYSTEM`, `RP_MBOX_SUSPEND_ACK`, `RP_MBOX_SUSPEND_CANCEL`, and `RP_MBOX_END_MSG`.

## Control flow
The header has no runtime logic. `omap_remoteproc.c` switches on these values in the mailbox callback and sends echo or suspend requests during start and PM transitions.

## Dependencies
There are no external include dependencies beyond normal C enum support. The values are part of the mailbox ABI with remote firmware and must remain stable.

## Integration points
The enum is consumed by `omap_remoteproc.c` and by remote firmware running on OMAP/DRA7 DSP/IPU cores. It lets the driver distinguish remoteproc control messages from normal vring indices, because control messages are deliberately placed far above expected notify IDs.

## Risks
Changing values breaks firmware ABI. Adding new values must keep `RP_MBOX_END_MSG` as the final sentinel and avoid overlap with virtqueue indices. Suspend state depends on firmware returning `ACK` or `CANCEL` with these exact constants.

## Test/build signals
Build validation is inclusion by `omap_remoteproc.c`. Runtime validation appears when echo replies, crash notifications, and suspend ACK/CANCEL messages are interpreted correctly instead of being treated as vring IDs.
