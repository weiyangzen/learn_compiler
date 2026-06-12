# Research: sources/linux/include/uapi/rdma/rdma_user_ioctl.h

## Purpose
Collects RDMA ioctl command numbers for MAD and HFI1 character-device interfaces while re-exporting the generic RDMA ioctl magic.

## Important APIs/Data Structures
- `IB_IOCTL_MAGIC` aliases `RDMA_IOCTL_MAGIC` for legacy source compatibility.
- `IB_USER_MAD_REGISTER_AGENT`, `IB_USER_MAD_UNREGISTER_AGENT`, `IB_USER_MAD_ENABLE_PKEY`, and `IB_USER_MAD_REGISTER_AGENT2` use MAD registration structures.
- `HFI1_IOCTL_ASSIGN_CTXT`, `HFI1_IOCTL_CTXT_INFO`, `HFI1_IOCTL_USER_INFO`, `HFI1_IOCTL_TID_UPDATE`, `HFI1_IOCTL_TID_FREE`, `HFI1_IOCTL_CREDIT_UPD`, `HFI1_IOCTL_RECV_CTRL`, `HFI1_IOCTL_POLL_TYPE`, `HFI1_IOCTL_ACK_EVENT`, `HFI1_IOCTL_SET_PKEY`, `HFI1_IOCTL_CTXT_RESET`, `HFI1_IOCTL_TID_INVAL_READ`, and `HFI1_IOCTL_GET_VERS` define HFI1 command numbers.

## Control Flow
- UMAD user space registers or unregisters agents with MAD-specific ioctls, then uses read/write traffic on the device.
- HFI1 user space follows a setup flow of assigning a context, reading context/base information, mapping resources, then controlling receive, events, P_Key, credits, and TIDs.

## Dependencies
- Includes `<rdma/ib_user_mad.h>`, `<rdma/hfi/hfi1_ioctl.h>`, and `<rdma/rdma_user_ioctl_cmds.h>`.

## Integration Points
- Ties together ioctl numbers and payload structures for UMAD and HFI1 char devices.
- Shares the same magic as the generic RDMA verbs ioctl header, but command-number ranges are allocated for MAD and HFI1 sections.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The comments reserve command-base ranges; new ioctl numbers must avoid colliding with MAD or HFI1 assignments.
- Because this header includes related payload headers, include-cycle sensitivity must be considered when editing dependencies.

## Test/Build Signals
- Build signal is UMAD/HFI1 tools compiling with ioctl macros.
- Runtime signals are successful MAD agent registration and HFI1 context/version ioctls returning expected data.

