# Research: sources/linux/include/uapi/linux/udmabuf.h

## Purpose
This header defines the ioctl ABI for creating DMA-BUF objects from userspace memory file descriptors.

## Important APIs/Data Structures
`UDMABUF_FLAGS_CLOEXEC` controls close-on-exec behavior. `struct udmabuf_create` describes a single memfd, offset, size, and flags. `struct udmabuf_create_item` and `struct udmabuf_create_list` describe multi-segment creation. Ioctls `UDMABUF_CREATE` and `UDMABUF_CREATE_LIST` submit those layouts.

## Control Flow
Userspace passes one or more memfd-backed ranges to the udmabuf device. The kernel validates ranges, pins or maps the backing memory as appropriate, and returns a DMA-BUF file descriptor.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
It connects userspace memory allocation, DMA-BUF sharing, and device drivers that import DMA-BUFs.

## Risks
Offsets and sizes are 64-bit ABI fields and must be page/range valid for the backing file. Multi-item list handling depends on correct flexible-array sizing.

## Test/Build Signals
Build checks include structure layout and ioctl encoding. Runtime signals include successful creation from valid memfds, CLOEXEC behavior, and rejection of invalid offsets, sizes, or counts.
