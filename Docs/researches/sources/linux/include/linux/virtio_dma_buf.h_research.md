# Research: sources/linux/include/linux/virtio_dma_buf.h

## Purpose
Declares dma-buf integration for virtio-backed shared buffers. It allows exporting dma-bufs with virtio-specific operations and querying their UUIDs.

## Important APIs/Data Structures
Defines `virtio_dma_buf_ops`, embedding `dma_buf_ops` and a `get_uuid` callback. Exports `virtio_dma_buf_export`, `is_virtio_dma_buf`, and `virtio_dma_buf_get_uuid`.

## Control Flow
A virtio producer exports a dma-buf with virtio ops and a UUID provider. Consumers can test whether a dma-buf is virtio-backed and request its UUID for cross-device or cross-process identification.

## Dependencies
Includes dma-buf, UUID, and virtio headers. It depends on dma-buf core lifetime rules and virtio device/buffer implementations.

## Integration Points
Used by virtio GPU or other virtio devices sharing buffers through dma-buf while needing stable UUID-based identification.

## Risks
The UUID callback must remain valid for the dma-buf lifetime. Consumers must not assume all dma-bufs from a virtio device support this interface. Export flags and dma-buf ops must preserve normal attachment and mapping semantics.

## Test/Build Signals
Build signals are virtio dma-buf producers and consumers. Runtime validation includes export/import, UUID retrieval, `is_virtio_dma_buf` checks, dma-buf attachment/mapping, and release ordering.
