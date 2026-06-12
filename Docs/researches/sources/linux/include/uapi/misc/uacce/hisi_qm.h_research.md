# Research: sources/linux/include/uapi/misc/uacce/hisi_qm.h

## Purpose
Defines HiSilicon queue manager UACCE ioctl extensions for queue pair context and information.

## Important APIs/data structures
Exports `struct hisi_qp_ctx`, `struct hisi_qp_info`, API version strings, and ioctls `UACCE_CMD_QM_SET_QP_CTX` and `UACCE_CMD_QM_SET_QP_INFO`.

## Control flow
User space using a UACCE queue passes queue pair context or queue pair info through these ioctls to configure accelerator queue state.

## Dependencies
Includes `linux/types.h`; it layers on the UACCE ioctl model from the sibling `uacce.h` header.

## Integration points
Used by HiSilicon accelerator drivers, UACCE user libraries, and queue-based crypto/compression accelerator workloads.

## Risks
Queue context contents are device-specific and must be validated. Version string mismatch can break user-space libraries expecting a particular queue manager ABI.

## Test/build signals
Signals include UACCE library compile tests, queue setup with each supported API version, accelerator job submission, and invalid context rejection.
