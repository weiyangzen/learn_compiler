# Research: sources/linux/include/xen/interface/hvm/ioreq.h

## Purpose
This header defines the HVM I/O request record exchanged between Xen and a device model when guest exits need PIO, MMIO, PCI config, time-offset, or mapcache invalidation emulation.

## Important APIs/Data Structures
Constants define direction (`IOREQ_READ`, `IOREQ_WRITE`), request states (`STATE_IOREQ_*`), and request types (`IOREQ_TYPE_PIO`, `IOREQ_TYPE_COPY`, `IOREQ_TYPE_PCI_CONFIG`, `IOREQ_TYPE_TIMEOFFSET`, `IOREQ_TYPE_INVALIDATE`). `struct ioreq` contains address, data or data pointer, repeat count, access size, notification event channel, state bitfield, pointer flag, direction, direction flag, and type.

## Control Flow
The VM-exit dispatcher prepares an `ioreq`, marks it ready, and notifies the device model through the event channel. The device model handles the operation, writes response data for reads, and transitions state to response-ready. PCI config addresses use a packed segment/bus/device/function/offset encoding.

## Dependencies
The header is self-contained apart from fixed-width integer types supplied by the including environment.

## Integration Points
It integrates with HVM device models and the HVM parameter page indices for I/O request pages. Event channels are used for notifications. PCI config requests align with the PCI frontend/backend concepts in `io/pciif.h`, although this header is for HVM emulation.

## Risks
Bitfield layout and state transitions are ABI-sensitive. Mishandling `data_is_ptr`, repeat counts, or access size can copy the wrong bytes. PCI config address packing must be decoded exactly or device-model emulation will target the wrong function/register.

## Test/Build Signals
Build signals are struct size and bitfield compatibility. Runtime tests should exercise read and write PIO/MMIO, repeated operations, pointer-backed data, PCI config cycles, and state-machine transitions under event-channel notification.
