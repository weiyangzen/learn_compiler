# Research: sources/linux/tools/include/uapi/linux/coredump.h

## Purpose

`coredump.h` defines a userspace coredump server handshake ABI. It describes request and acknowledgment messages, feature flags, versioned structure sizes, and single-byte status markers.

## Important APIs and Data Structures

Important flags are `COREDUMP_KERNEL`, `COREDUMP_USERSPACE`, `COREDUMP_REJECT`, and `COREDUMP_WAIT`. `struct coredump_req` carries `size`, `size_ack`, and supported feature `mask`. `struct coredump_ack` carries its own `size`, a spare field, and the requested feature mask. `enum coredump_mark` reports validation outcomes such as min-size, max-size, unsupported mask, conflicting options, and successful request/ack exchange.

## Control Flow

The documented flow is a socket handshake. The kernel sends `coredump_req`; userspace reads or peeks it, chooses a compatible `coredump_ack` size no larger than `size_ack`, sets only supported mask bits, and sends the acknowledgment. The kernel then writes a marker byte describing success or failure.

## Dependencies

The file includes `<linux/types.h>` for `__u32` and `__u64`. It otherwise stands alone.

## Integration Points

This header integrates kernel coredump generation policy with a userspace coredump server. The size fields are the forward/backward compatibility mechanism for future extension.

## Risks

Userspace must not send unsupported flags or oversized acknowledgments. Conflicting mask bits can cause rejection. Implementations must handle larger future request structures by discarding unknown tail bytes and must not assume only version-zero sizes forever.

## Test and Build Signals

Signals include struct size checks matching `COREDUMP_REQ_SIZE_VER0` and `COREDUMP_ACK_SIZE_VER0`, handshake tests for every marker condition, and successful coredump generation or rejection based on selected mask bits.
