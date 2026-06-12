# Research: sources/linux/net/bluetooth/hidp/hidp.h

## Purpose

`hidp.h` is the shared internal and userspace-facing contract for the Bluetooth HIDP module. It defines HIDP protocol header constants, ioctl numbers, request/response structures, session state, the `hidp_session` object layout, and cross-file function declarations used by `core.c` and `sock.c`.

## Important APIs and Data Structures

- HIDP header masks and transaction constants define the protocol byte layout: transaction type in the high nibble and parameters/report type in the low nibble.
- Handshake, control, data report, and protocol mode constants encode HIDP wire values.
- Ioctls include `HIDPCONNADD`, `HIDPCONNDEL`, `HIDPGETCONNLIST`, and `HIDPGETCONNINFO`.
- `struct hidp_connadd_req` carries userspace inputs for adding a connection: control/interrupt socket fds, parser/report descriptor data, identity fields, flags, idle timeout, and name.
- `struct hidp_conndel_req`, `struct hidp_conninfo`, and `struct hidp_connlist_req` support delete and query operations.
- `enum hidp_session_state` models idling, preparing, and running startup states.
- `struct hidp_session` stores runtime, connection, device, report, input, and temporary buffer state for one HIDP connection.
- Cross-file declarations expose connection management APIs from `core.c` and socket registration APIs from `sock.c`.

## Control Flow

The header does not execute control flow directly, but it shapes the module flow. Userspace ioctl structures are copied by `sock.c`, passed to `core.c`, and become `hidp_session` fields. Protocol constants are used by `core.c` to construct outbound HIDP frames and decode inbound frames. The session state enum lets startup wait until the kthread and device registration path have advanced beyond idling/preparing.

## Dependencies

- Kernel type definitions, HID core types, krefs, Bluetooth address types, and L2CAP connection declarations.
- Userspace pointer annotations are used in ioctl structures, especially the report descriptor pointer and connection-list output pointer.
- `HID_MAX_BUFFER_SIZE` from HID headers bounds the temporary input report buffer.

## Integration Points

- `core.c` owns `struct hidp_session` allocation and all protocol/session behavior.
- `sock.c` uses the ioctl constants and request structures to translate socket ioctls into core operations.
- The Makefile links both users of this header into a single `hidp` module.
- Module init in `core.c` depends on `hidp_init_sockets()` declared here, while module exit depends on `hidp_cleanup_sockets()`.

## Risks

- The ioctl structures are ABI-sensitive. Changing field order, sizes, or pointer representation would break userspace.
- `HIDP_DATA_RTYPE_OUPUT` is spelled as in the source and is used throughout the implementation; correcting the spelling without compatibility aliases would break compilation.
- `struct hidp_session` is internal but shared across core code; adding fields that affect locking or lifetime requires matching updates in allocation, teardown, and thread paths.
- Flags such as `HIDP_WAITING_FOR_RETURN` and `HIDP_WAITING_FOR_SEND_ACK` are bit positions in `session->flags`; accidental overlap with request flags would corrupt report synchronization.

## Test and Build Signals

- Header changes should compile both `core.o` and `sock.o` together.
- ABI-sensitive changes require compat ioctl review for 32-bit userspace on 64-bit kernels.
- Protocol constant changes should be validated by raw report, output report, virtual cable unplug, and boot protocol input tests.
