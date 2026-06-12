# Research: sources/linux/drivers/platform/x86/amd/hsmp/hsmp.c

## Purpose
`hsmp.c` is the common AMD HSMP mailbox layer. It validates HSMP messages, serializes per-socket mailbox access, implements the user ioctl path, maps metrics-table support, and registers the shared misc character device.

## Important APIs/Data Structures
The central external type is `struct hsmp_message` from `asm/amd/hsmp.h`, validated against `hsmp_msg_desc_table`. Runtime state comes from static `struct hsmp_plat_device hsmp_pdev` and per-socket `struct hsmp_socket`, including callback `amd_hsmp_rdwr` supplied by ACPI or platform front ends.

## Control Flow
`hsmp_send_message` validates the message, checks socket bounds, takes the socket semaphore, and calls `__hsmp_send_message`. The low-level routine clears status, writes arguments, writes the message ID, polls response with short then longer sleeps, maps SMU status codes to Linux errors, and copies response words. The ioctl path copies a user message, enforces read/write file-mode permissions against GET/SET message type, sends it, and copies responses back. Helper functions implement test, protocol version caching, metrics table DRAM mapping, and misc registration.

## Dependencies
It depends on common HSMP uapi/message description tables, front-end read/write callbacks, semaphores, user-copy helpers, miscdevice registration, and IO memory copying.

## Integration Points
Front ends call exported `AMD_HSMP` namespace helpers. User space uses `/dev/hsmp` through ioctls. Sysfs and hwmon paths call `hsmp_msg_get_nargs` and `hsmp_metric_tbl_read`.

## Risks
Message validation correctness depends entirely on `hsmp_msg_desc_table`. Firmware stalls are limited by a 100 ms timeout but still block the semaphore. Metrics-table reads require exact size and a previously mapped DRAM address.

## Test/Build Signals
Tests should exercise valid and invalid message IDs, GET/SET file mode enforcement, timeout and SMU error status mapping, multi-socket semaphore serialization, protocol version caching, and metrics table read sizing.
