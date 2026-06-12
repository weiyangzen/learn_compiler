# Research: sources/linux/include/uapi/linux/tee.h

## Purpose
`tee.h` defines the Trusted Execution Environment character-device ioctl ABI. As a UAPI file, its main purpose is to freeze numeric constants, structure layouts, and feature flags that user programs and kernel code must interpret identically.

## Important APIs/data structures
Key declarations include structs/enums `tee_ioctl_version_data, tee_ioctl_shm_alloc_data, tee_ioctl_buf_data, tee_ioctl_param, tee_ioctl_open_session_arg, tee_ioctl_invoke_arg, tee_ioctl_cancel_arg, tee_ioctl_close_session_arg, tee_iocl_supp_recv_arg, tee_iocl_supp_send_arg, and 3 more`; ioctl or command macros `TEE_IOC_MAGIC, TEE_IOC_BASE, TEE_IOC_VERSION, TEE_IOC_SHM_ALLOC, TEE_IOCTL_PARAM_ATTR_TYPE_NONE, TEE_IOCTL_PARAM_ATTR_TYPE_VALUE_INPUT, TEE_IOCTL_PARAM_ATTR_TYPE_VALUE_OUTPUT, TEE_IOCTL_PARAM_ATTR_TYPE_VALUE_INOUT, TEE_IOCTL_PARAM_ATTR_TYPE_MEMREF_INPUT, TEE_IOCTL_PARAM_ATTR_TYPE_MEMREF_OUTPUT, and 29 more`; and notable constants/attributes `TEE_IOC_MAGIC, TEE_IOC_BASE, TEE_MAX_ARG_SIZE, TEE_GEN_CAP_GP, TEE_GEN_CAP_PRIVILEGED, TEE_GEN_CAP_REG_MEM, TEE_GEN_CAP_MEMREF_NULL, TEE_GEN_CAP_OBJREF, TEE_MEMREF_NULL, TEE_OBJREF_NULL, TEE_IMPL_ID_OPTEE, TEE_IMPL_ID_AMDTEE, TEE_IMPL_ID_TSTEE, TEE_IMPL_ID_QTEE, and 38 more`.
The header exposes 53 preprocessor definitions, 13 named struct/union/enum references, and 0 enum entries or anonymous-enum constants detected from the file.

## Control flow
clients query TEE version/capabilities, allocate/register shared memory, open sessions, invoke commands or object operations, cancel/close sessions, and participate in supplicant receive/send flows using TEE_IOC_* requests and packed parameter arrays. The header itself has no executable control flow; it describes the data and command values that drive kernel dispatch in the relevant subsystem.

## Dependencies
Direct includes: <linux/ioctl.h>, <linux/types.h>. These are the only dependencies visible in the listed source file.

## Integration points
depends on linux/ioctl.h and linux/types.h; shared by OP-TEE, AMDTEE, TSTEE, QTEE, libteec, and tee-supplicant style users. Downstream user-space tools should include this header through the exported kernel UAPI or libc packaging rather than copying numeric values locally.

## Risks
ioctl buffers contain user pointers, shared-memory IDs, object references, UUID/login metadata, and variable parameter counts; callers must keep TEE_MAX_ARG_SIZE, NULL sentinel values, and direction attributes consistent. Because this is exported ABI, reserved fields, padding, command numbers, and enum values should be treated as stable and extended only in compatible ways.

## Test/build signals
Build signal is primarily header self-consistency: the file should preprocess with its direct includes, compile in both C and userspace UAPI contexts where applicable, and keep generated ioctl/netlink constants stable. Practical tests are subsystem-specific: compile a small userspace include test for `sources/linux/include/uapi/linux/tee.h`, exercise representative ioctl/netlink/socket-option calls when hardware or kernel support exists, and verify that any struct-size changes are intentional ABI extensions.
