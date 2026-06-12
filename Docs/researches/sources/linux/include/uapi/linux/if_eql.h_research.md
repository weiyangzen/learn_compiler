# Research: sources/linux/include/uapi/linux/if_eql.h

## Purpose
This header defines the legacy EQL serial line load-balancing interface ABI. It provides defaults, private ioctl numbers, and master/slave configuration structures.

## Important APIs and Data Structures
Constants include default slave priority, default maximum slaves, default MTU, reschedule interval, and private ioctl IDs for enslave, emancipate, get/set slave config, and get/set master config. `master_config`, `slave_config`, and `slaving_request` carry balancing parameters and target device names.

## Control Flow
User space configures an EQL master by adding or removing slave devices and reading or writing master/slave settings through private network-device ioctls.

## Dependencies
The header assumes `HZ` and `SIOCDEVPRIVATE` are available from surrounding networking headers; it does not include them itself.

## Integration Points
It integrates with the legacy EQL network driver and old configuration utilities for serial-line load balancing.

## Risks
The ABI is old and private-ioctl based. Device names and priority settings must refer to existing interfaces, and `HZ`-based timing can vary by kernel configuration.

## Test and Build Signals
Build signals include EQL utilities compiling in a networking include context. Runtime signals include successful enslave/emancipate operations, master/slave config queries, and traffic distribution according to priority.
