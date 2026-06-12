# Research: sources/linux/include/uapi/linux/atm_tcp.h

## Purpose
`atm_tcp.h` defines ATMTCP encapsulation headers, control messages, and ioctls used to emulate ATM over TCP connections.

## Important APIs/Data Structures
`struct atmtcp_hdr` carries VPI, VCI, and payload length, with `ATMTCP_HDR_MAGIC` indicating a control command. Control values include open and close. `struct atmtcp_control` carries type, VPI/VCI, requested result, and local/remote ATM addresses. Ioctls include `SIOCSIFATMTCP`, `ATMTCP_CREATE`, and `ATMTCP_REMOVE`.

## Control Flow
Userspace configures an ATM interface for ATMTCP mode, creates persistent ATMTCP endpoints, and exchanges data/control frames with ATMTCP headers over TCP transport.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atm.h`, `linux/atmioc.h`, and `linux/atmdev.h`.

## Integration Points
It integrates ATM protocol testing or tunneling environments with TCP-based ATM emulation.

## Risks
ATMTCP is an emulation/control ABI, so mismatched header parsing can corrupt frame boundaries. Persistent endpoint lifecycle must handle close/remove cleanup.

## Test/Build Signals
Signals include UAPI compilation, interface mode ioctl tests, create/remove lifecycle tests, and open/close/data frame interop tests.
