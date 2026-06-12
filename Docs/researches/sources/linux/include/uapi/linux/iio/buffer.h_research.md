# Research: sources/linux/include/uapi/linux/iio/buffer.h

## Purpose
Defines IIO buffer DMA-BUF ioctl commands and the iio_dmabuf descriptor used to attach, detach, enqueue, and request buffer fds.

## Important APIs/Data Structures
This UAPI header exposes include guard `_UAPI_IIO_BUFFER_H_`, 6 object-like macros, 0 function-like macros, 1 named struct/union declarations, 0 enum declarations. Named structures/unions: `iio_dmabuf`. Enum namespaces: none. Function-like helper macros: none. Dominant constant families: `IIO_BUFFER` (6).

Representative constants and aliases:
- `IIO_BUFFER_DMABUF_CYCLIC` = `(1 << 0)`
- `IIO_BUFFER_DMABUF_SUPPORTED_FLAGS` = `0x00000001`
- `IIO_BUFFER_GET_FD_IOCTL` = `_IOWR('i', 0x91, int)`
- `IIO_BUFFER_DMABUF_ATTACH_IOCTL` = `_IOW('i', 0x92, int)`
- `IIO_BUFFER_DMABUF_DETACH_IOCTL` = `_IOW('i', 0x93, int)`
- `IIO_BUFFER_DMABUF_ENQUEUE_IOCTL` = `_IOW('i', 0x94, struct iio_dmabuf)`

## Control Flow
User space issues IIO_BUFFER_* ioctls with an iio_dmabuf fd/flags payload; the driver validates supported flags before queueing or sharing buffers.

For compiler-facing analysis, the only direct execution-like behavior is preprocessing: include guards select one definition set, `#include` directives pull in prerequisite type/ioctl/socket definitions, and macros or enum ordinals become constants consumed by kernel and user-space code.

## Dependencies
Direct includes: `<linux/types.h>`. These dependencies provide fixed-width integer types, socket address families, byte-order helpers, ioctl encoders, or neighboring protocol structures needed for the exported ABI. The report was prepared from this listed source file and its literal include list only.

## Integration Points
Industrial I/O character devices, DMA-BUF sharing, and high-throughput sensor acquisition paths use this ABI.

Because this file is under `include/uapi`, its values are part of the kernel-user boundary. Consumers should treat structure layout, ioctl/netlink/socket option numbers, enum ordinals, and macro values as compatibility-sensitive.

## Risks
File descriptor lifetime, cyclic-buffer support, and unsupported flag bits need strict validation to avoid stale or misqueued buffers.

General UAPI risks also apply: padding and alignment must remain stable, values may be sparse or reserved for compatibility, and new constants should be appended in the correct namespace rather than renumbering existing entries.

## Test/Build Signals
IIO buffer ioctl tests, DMA-BUF attach/enqueue smoke tests, and header compilation are useful signals. Additional low-level signals are successful UAPI header export, C compilation in both kernel and user-space include contexts, and cross-architecture checks for any structures or ioctl numbers encoded by this header.
