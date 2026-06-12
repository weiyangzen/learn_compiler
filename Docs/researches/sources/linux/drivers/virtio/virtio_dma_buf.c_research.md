# Research: sources/linux/drivers/virtio/virtio_dma_buf.c

## Purpose

`virtio_dma_buf.c` defines helper APIs for dma-bufs that represent virtio exported objects. It ensures exported dma-bufs use virtio-specific operations and allows other virtio drivers to test and query a buffer's UUID.

## Important APIs/Data Structures

- `virtio_dma_buf_export()` validates export operations and delegates to `dma_buf_export()`.
- `virtio_dma_buf_attach()` is the mandatory attach callback used to identify virtio dma-bufs and optionally call device-specific attach handling.
- `is_virtio_dma_buf()` tests whether a dma-buf uses `virtio_dma_buf_attach`.
- `virtio_dma_buf_get_uuid()` calls the virtio dma-buf operation's `get_uuid()` method.
- `struct virtio_dma_buf_ops` embeds ordinary `struct dma_buf_ops` and adds virtio-specific callbacks.

## Control Flow

Export validation checks that `exp_info->ops` exists, that its attach callback is exactly `virtio_dma_buf_attach`, and that the enclosing virtio ops provide `get_uuid`. Attach calls optional `device_attach` and returns its status. UUID lookup first verifies that the buffer is a virtio dma-buf, then dispatches to `get_uuid`.

## Dependencies

The file depends on the dma-buf subsystem, `linux/virtio_dma_buf.h`, module exports, and the `DMA_BUF` namespace import.

## Integration Points

- Used by virtio drivers that export shareable objects through dma-buf.
- Allows consumers to distinguish virtio-backed dma-bufs from generic dma-bufs.
- Provides a common UUID query mechanism for cross-device virtio object sharing.

## Risks

- Identification is based on function-pointer equality for the attach callback; wrappers or alternate attach functions will not be recognized.
- `virtio_dma_buf_get_uuid()` assumes the ops container is a `struct virtio_dma_buf_ops` after validation.
- Export rejects missing `get_uuid`, so drivers must provide stable object identity.

## Test/Build Signals

Build signals include `CONFIG_VIRTIO_DMA_SHARED_BUFFER`, `CONFIG_DMA_SHARED_BUFFER`, exported symbol resolution, and namespace import correctness. Runtime signals include successful export with valid ops, `-EINVAL` for invalid ops or non-virtio buffers, optional `device_attach` invocation, and successful UUID retrieval.
