# Research: sources/linux/include/linux/psp-platform-access.h

## Purpose
Declares the AMD PSP platform-access mailbox interface used by drivers outside CCP to communicate with platform firmware features.

## Important APIs/Data Structures
`enum psp_platform_access_msg` lists platform message IDs. `struct psp_req_buffer_hdr` carries payload size and status. `struct psp_request` combines the header with a payload pointer. APIs are `psp_send_platform_access_msg()`, `psp_ring_platform_doorbell()`, and `psp_check_platform_access_status()`.

## Control Flow
Callers first check platform-access readiness, then either send a request buffer or ring a doorbell message. Return codes distinguish busy/recovery, missing PSP device, timeout, and firmware/device errors.

## Dependencies
Includes `linux/psp.h` for mailbox register bit definitions.

## Integration Points
Platform feature drivers such as firmware update, HSTI, I2C, or dynamic boost functionality can use this interface.

## Risks
The request buffer is firmware-facing, so payload size, packing, and status handling must match PSP expectations. Callers must handle `-EBUSY` and timeout paths.

## Test/Build Signals
Build coverage from PSP platform clients and runtime probe tests for ready, unavailable, busy, and timeout paths are the main signals.
