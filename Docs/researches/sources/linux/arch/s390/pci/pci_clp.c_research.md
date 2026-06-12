# Research: sources/linux/arch/s390/pci/pci_clp.c

## Purpose
Implements the s390 CLP control path for zPCI: querying function metadata, enabling or disabling
function handles, listing discovered functions, and exposing a raw CLP misc device interface.

## Important APIs/Data Structures
Core helpers are the inline CLP instruction wrappers `clp_get_ilp()` and `clp_req()`, the request-
block allocators, the query/store routines `clp_query_pci_fn()` and `clp_query_pci_fngrp()`, state-
changing operations such as `clp_enable_fh()` and `clp_disable_fh()`, discovery helpers such as
`clp_scan_pci_devices()` and `clp_refresh_fh()`, and the `/dev/clp` misc device file operations.

## Control Flow
The file repeatedly allocates one CLP block, fills a request header, issues the CLP instruction,
validates the response code, and copies parsed fields into a `struct zpci_dev` or a temporary list
entry. The ioctl path splits into immediate commands versus page-sized request/response blocks,
validates the request format, dispatches to base or PCI CLP verbs, and copies the result back to
userspace.

## Dependencies
Depends on CLP architecture headers, the uapi CLP request layouts, PCI discovery structures, kernel
miscdevice support, and `pci_bus.h`. It also relies on external zPCI object helpers such as
`zpci_create_device()`, `get_zdev_by_fid()`, and `update_uid_checking()`.

## Integration Points
This file is the firmware-facing discovery and state-management backend used by initial scans,
event-driven handle refresh, function enable/disable, sysfs UID checks, and user-facing CLP
passthrough. It effectively translates CLP protocol packets into in-kernel zPCI objects.

## Risks
Risks center on firmware response validation, stale or inconsistent function handles, and the fact
that some flows use GFP contexts such as `GFP_ATOMIC` or `GFP_NOWAIT`. The ioctl path also has ABI
risk because it trusts caller-supplied page buffers after only field-level validation, so malformed
requests or unsupported commands must fail cleanly.

## Test/Build Signals
Build and runtime signals include the `builtin_misc_device(clp_misc_device)` registration, the
inline assembly use of the CLP instruction, and the many exported CLP helpers consumed by the rest
of the zPCI stack. There are no dedicated tests in the file; real validation is successful
discovery, enable/disable cycles, and ioctl round-trips against firmware.
