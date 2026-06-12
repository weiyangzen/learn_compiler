# Research: sources/linux/arch/powerpc/platforms/powernv/opal-prd.c

## Purpose
`opal-prd.c` implements the Linux side of the OPAL Runtime Diagnostics (PRD) channel: a misc character device for userspace PRD daemons, notifier-backed inbound message queuing, firmware memory mapping, and direct SCOM ioctl helpers.

## Important APIs/Data Structures
- `struct opal_prd_msg` and `struct opal_prd_msg_queue_item`: encapsulate variable-sized PRD payloads.
- `opal_prd_open()`: enforces single-user access with `atomic_xchg(&prd_usage, 1)`.
- `opal_prd_mmap()`: maps only reserved-memory ranges labeled with `ibm,prd-label`.
- `opal_prd_read()` / `opal_prd_write()`: userspace transport for OPAL PRD messages.
- `opal_prd_ioctl()`: supports `OPAL_PRD_GET_INFO`, `OPAL_PRD_SCOM_READ`, and `OPAL_PRD_SCOM_WRITE`.

## Control Flow
- The module platform driver probes only once on the `ibm,opal-prd` node and stores `prd_node`.
- Probe registers message notifiers for `OPAL_MSG_PRD` and `OPAL_MSG_PRD2`, then registers `/dev/opal-prd` as a misc device.
- Firmware-originated PRD messages are copied in notifier context, appended to `opal_prd_msg_queue`, and wake blocked readers.
- Userspace can poll, read queued messages, write outbound PRD messages via `opal_prd_msg()`, map approved firmware memory, and issue direct SCOM ioctls.
- Release sends an `OPAL_PRD_MSG_TYPE_FINI` message and frees the single-user lock.

## Dependencies
- Linux miscdevice, file operations, polling, mmap, reserved-memory OF parsing.
- OPAL PRD message API and OPAL XSCOM helpers.

## Integration Points
- `opal.c` creates the `ibm,opal-prd` platform device.
- Intended peer is a userspace PRD daemon that speaks the OPAL PRD protocol and may map reserved-memory windows.
- Uses the common OPAL message-notifier framework for inbound messages.

## Risks
- The misc device exposes privileged firmware diagnostics and SCOM access to userspace.
- Queueing occurs in atomic context; allocation failure drops firmware messages.
- `mmap` safety depends on DT reserved-memory labeling being correct and non-overlapping.

## Test/Build Signals
- Built as a loadable OF platform module via `module_platform_driver`.
- Healthy runtime signals include successful misc-device registration and functioning notifier registration for both PRD message types.
