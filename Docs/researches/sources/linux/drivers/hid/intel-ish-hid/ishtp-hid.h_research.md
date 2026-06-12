# Research: sources/linux/drivers/hid/intel-ish-hid/ishtp-hid.h

## Purpose
This header defines the private protocol and shared state between the ISHTP HID client driver and the HID low-level glue. It describes host-interface messages, command IDs, per-client state, per-HID state, and cross-file helper prototypes.

## Important APIs/Data Structures
- Fixed HID identity constants are `ISH_HID_VENDOR`, `ISH_HID_PRODUCT`, and `ISH_HID_VERSION`.
- `struct hostif_msg_hdr`, `hostif_msg`, and `hostif_msg_to_sensor` define the firmware HID host-interface framing.
- `struct device_info`, `ishtp_version`, `report`, and `report_list` model enumeration and input aggregation payloads.
- Host interface command IDs cover descriptor retrieval, feature/input GET/SET, input publication, report lists, and device enumeration/addition.
- `struct ishtp_cl_data` stores HID service initialization flags, firmware devices, descriptors, HID device pointers, wait queues, stats, work items, and ISHTP client/device pointers.
- `struct ishtp_hid_data` stores per-HID request and raw-buffer state.
- Function prototypes connect HID LL glue with the ISHTP client.

## Control Flow
The header does not execute code, but it defines the state machine used by the implementation: enumerate devices, fetch HID descriptors, fetch report descriptors, register HID devices, then handle GET/SET and published input reports. Completion flags and wait queues in `struct ishtp_cl_data` and `struct ishtp_hid_data` are the synchronization points for that flow.

## Dependencies
- Linux HID types are consumed by function prototypes and state fields through including C files.
- ISHTP bus/device types are referenced through the included client interface.
- Trace callback type `ishtp_print_log` is expected from the ISHTP interface.

## Integration Points
- Included by both `ishtp-hid.c` and `ishtp-hid-client.c`.
- Message command constants must match ISH firmware HID service protocol.
- HID core-facing functions declared here are implemented across the two C files.
- Trace macro routes HID client messages through the ISHTP trace callback.

## Risks
- Packed protocol structures must match firmware byte layout exactly.
- `MAX_HID_DEVICES` bounds descriptor and HID device arrays; firmware reporting more devices would exceed represented capacity unless guarded by users.
- Shared flags are plain booleans synchronized by wait queues/workqueue ordering rather than heavier locking.
- The trace macro ignores its `client` parameter and relies on global callback state.

## Test/Build Signals
- Compile-time users validate the host-interface structure layouts and prototypes.
- Runtime protocol validation in `ishtp-hid-client.c` is the main signal that command constants and payload structures match firmware.
- HID device registration validates descriptor arrays populated through these structures.
