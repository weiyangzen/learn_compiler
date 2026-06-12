# Research: sources/linux/arch/x86/include/uapi/asm/amd_hsmp.h

## Purpose
Defines the userspace ABI for AMD HSMP, the Host System Management Port mailbox interface used to exchange management messages with supported AMD platforms.

## Important APIs/Data Structures
Important elements are `HSMP_MAX_MSG_LEN`, `enum hsmp_message_ids`, `struct hsmp_message`, `enum hsmp_msg_type`, `enum hsmp_proto_versions`, `struct hsmp_msg_desc`, `struct hsmp_metric_table`, and the ioctl `HSMP_IOCTL_CMD`.

## Control Flow
Userspace fills a `struct hsmp_message` with a message ID, arguments, and response storage, then issues `HSMP_IOCTL_CMD`. The header’s enums and descriptors encode what each transaction expects in terms of argument count, response size, and semantic type.

## Dependencies
Includes `linux/types.h` and relies on the ioctl encoding API. Kernel and firmware implementations must interpret the same message IDs and payload sizing rules.

## Integration Points
Forms the stable contract between userspace management tools and the x86 AMD HSMP driver. It is closely tied to platform firmware features and monitoring/control utilities.

## Risks
ABI drift or incorrect message metadata can cause bad firmware commands, invalid sensor reads, or misconfiguration of platform controls. Because this is management-plane I/O, mistakes can affect thermals, power, or system stability.

## Test/Build Signals
Build signal is UAPI export and ioctl structure visibility. Runtime signal is successful HSMP ioctls with correctly sized requests and expected response payloads across supported protocol versions.
