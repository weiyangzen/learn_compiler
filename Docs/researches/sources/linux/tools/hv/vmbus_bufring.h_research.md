# Research: sources/linux/tools/hv/vmbus_bufring.h

## Purpose

`vmbus_bufring.h` defines the userspace VMBus ring-buffer and integration-component message structures used by Hyper-V tools.

## Important APIs and Data Structures

- `struct vmbus_bufring` mirrors the shared ring header with read/write indexes, interrupt mask, pending send fields, feature bits, page padding, and flexible data area.
- `struct vmbus_br` is a local wrapper containing a ring pointer, data size, and private write index.
- `struct vmbus_chanpkt_hdr` and `struct vmbus_chanpkt` define VMBus channel packet headers.
- `struct vmbuspipe_hdr`, `struct ic_version`, `struct icmsg_negotiate`, and `struct icmsg_hdr` describe Hyper-V integration component payload headers.
- Inline helpers compute available write/read space.

## Control Flow

There is no standalone runtime control flow. Inline space calculations compare current ring indexes and account for circular wraparound; C files use the declarations to map, send, receive, and negotiate IC messages.

## Dependencies

The header depends on fixed-width integer types, packed-struct support, `BIT()` from included tool headers or compiler context, and consumers that honor the VMBus ABI layout.

## Integration Points

It is included by `vmbus_bufring.c` and `hv_fcopy_uio_daemon.c`, forming the contract between the UIO ring mapping and Hyper-V file-copy protocol handling.

## Risks

Struct layout must remain ABI-compatible with the kernel/host VMBus ring format. Packed structs can trigger unaligned access concerns, which the Makefile suppresses for these tools. Available-space helpers assume indexes are read consistently from shared memory.

## Test and Build Signals

Compile success verifies all message types and macros resolve. Runtime validation comes through successful fcopy version negotiation and packet exchange using the ring helpers.
