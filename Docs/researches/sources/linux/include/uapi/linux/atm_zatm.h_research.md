# Research: sources/linux/include/uapi/linux/atm_zatm.h

## Purpose
`atm_zatm.h` defines private ioctl data for ZATM adapter buffer pool inspection and configuration.

## Important APIs/Data Structures
Ioctls `ZATM_GETPOOL`, `ZATM_GETPOOLZ`, and `ZATM_SETPOOL` operate through `atmif_sioc`. `struct zatm_pool_info` reports reference count, low/high watermarks, next threshold, and offsets. `struct zatm_pool_req` identifies a pool and carries `zatm_pool_info`. Constants name OAM, AAL0, AAL5 base, and last pool indices, plus timer history size.

## Control Flow
Userspace queries or sets a selected pool by passing `zatm_pool_req` through the driver-private ATM ioctl. The zeroing variant retrieves and resets selected statistics.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atmioc.h`, and `linux/atmdev.h`.

## Integration Points
It integrates ZATM adapter management utilities with the ATM SAR private ioctl namespace.

## Risks
Pool identifiers and thresholds are hardware-specific. Bad pool settings can cause allocation failure, dropped cells, or poor latency.

## Test/Build Signals
Signals include UAPI compilation, valid pool query/set tests on ZATM hardware, zeroing behavior tests, and out-of-range pool rejection.
