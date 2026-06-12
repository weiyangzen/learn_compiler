# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/mock_dmabuf.h

## Purpose
This header defines the private storage for the mock dma-buf exporter used by GEM selftests.

## Important APIs/Data Structures
`struct mock_dmabuf` stores `npages` and a flexible array of page pointers. `to_mock()` converts a `struct dma_buf *` to the private mock structure through `buf->priv`.

## Control Flow
The header has no independent runtime control flow. Its inline conversion is used by every callback in `mock_dmabuf.c`.

## Dependencies
It includes Linux dma-buf definitions and depends on `struct page` being available through kernel headers.

## Integration Points
It is included by the mock exporter implementation and by selftests that need the mock dma-buf function body through local inclusion patterns.

## Risks
The conversion assumes all dma-bufs passed to these callbacks were exported with a `struct mock_dmabuf` private pointer. Passing a foreign dma-buf would be invalid.

## Test/Build Signals
Build signals are successful inclusion with dma-buf types. Runtime signals are indirect: mock dma-buf callbacks safely access `npages` and `pages[]` through `to_mock()`.
