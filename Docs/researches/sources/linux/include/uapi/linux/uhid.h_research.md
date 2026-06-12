# Research: sources/linux/include/uapi/linux/uhid.h

## Purpose
This header defines the userspace HID device ABI for `/dev/uhid`, allowing a process to create and service virtual HID devices.

## Important APIs/Data Structures
`enum uhid_event_type` names lifecycle and report events such as `UHID_CREATE2`, `UHID_INPUT2`, `UHID_GET_REPORT`, and `UHID_SET_REPORT`. Payload structs include `uhid_create2_req`, `uhid_start_req`, `uhid_input2_req`, `uhid_output_req`, report request/reply structures, and legacy compatibility layouts. `struct uhid_event` is the packed tagged union that carries all requests and replies. `UHID_DATA_MAX` fixes report payload capacity.

## Control Flow
Userspace writes create/input/report-reply events to `/dev/uhid` and reads kernel-generated start/stop/open/close/output/report-request events. The `type` field selects the union member, and short events are zero-extended by convention.

## Dependencies
It includes `linux/input.h`, `linux/types.h`, and `linux/hid.h`.

## Integration Points
It integrates virtual HID daemons with the kernel HID and input subsystems.

## Risks
All public structures are packed to stabilize ABI, so callers must not assume natural alignment. Legacy events remain supported but lack newer feature access.

## Test/Build Signals
Build signals include compiling UHID clients against current and legacy structs. Runtime signals include creating a virtual HID device, receiving open/output events, and successful get/set report handshakes.
