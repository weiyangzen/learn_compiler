# Research: sources/linux/include/uapi/linux/pr.h

## Purpose
Defines block persistent-reservation ioctls and data structures for SCSI/NVMe-style reservation management through block devices.

## Important APIs/Data Structures
Exports reservation status/type enums, payload structs `pr_reservation`, `pr_registration`, `pr_preempt`, `pr_clear`, `pr_read_keys`, and `pr_read_reservation`, plus `IOC_PR_*` ioctl commands and `PR_KEYS_MAX`.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 8 ioctl-style command encodings. Representative structs: `pr_reservation`, `pr_registration`, `pr_preempt`, `pr_clear`, `pr_read_keys`, `pr_read_reservation`. Representative enums: `pr_status`, `pr_type`. Representative macros: `_UAPI_PR_H`, `PR_FL_IGNORE_KEY`, `IOC_PR_REGISTER`, `IOC_PR_RESERVE`, `IOC_PR_RELEASE`, `IOC_PR_PREEMPT`, `IOC_PR_PREEMPT_ABORT`, `IOC_PR_CLEAR`, `IOC_PR_READ_KEYS`, `IOC_PR_READ_RESERVATION`, `PR_KEYS_MAX`.

## Control Flow
Userspace registers a key, reserves a device with a reservation type, releases/preempts/clears reservations, or reads keys/reservation state; the block layer or device driver maps these requests to transport-specific commands.

## Dependencies
Includes `linux/types.h` and `linux/ioctl.h`. Direct includes: `linux/types.h`. Include guard: `_UAPI_PR_H`. Representative ioctl commands: `IOC_PR_REGISTER`, `IOC_PR_RESERVE`, `IOC_PR_RELEASE`, `IOC_PR_PREEMPT`, `IOC_PR_PREEMPT_ABORT`, `IOC_PR_CLEAR`, `IOC_PR_READ_KEYS`, `IOC_PR_READ_RESERVATION`.

## Integration Points
Used by multipath, cluster storage stacks, block-layer reservation helpers, SCSI persistent reservations, NVMe reservations, and storage test tools.

## Risks
Reservation keys and types affect multi-host exclusion; wrong struct layout, key endianness assumptions, or insufficient buffer validation can cause data-availability failures.

## Test/Build Signals
Signals include userspace compile tests, block ioctl number checks, scsi_debug or NVMe reservation tests, and error-path coverage for undersized key buffers.
