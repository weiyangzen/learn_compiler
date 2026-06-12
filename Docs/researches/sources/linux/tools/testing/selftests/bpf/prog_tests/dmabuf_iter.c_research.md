# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/dmabuf_iter.c

## Purpose
Tests BPF dma-buf iterator output and open-coded iteration over real dma-buf objects.

## Important APIs/data structures
Uses `dmabuf_iter` skeleton, `/dev/udmabuf`, `/dev/dma_heap/system`, `memfd_create`, `UDMABUF_CREATE`, `DMA_HEAP_IOCTL_ALLOC`, and `DMA_BUF_SET_NAME_B`. `DmabufInfo` models iterator output fields: inode, size, name, and exporter.

## Control flow
The test loads the skeleton, seeds a map with expected buffer names, creates one udmabuf and one system-heap dma-buf, attaches iterator programs, and runs subtests for finite reads, default iterator parsing, many buffers, and direct open-coded program execution.

## Dependencies
Requires dma-buf devices, dma heap support, udmabuf support, iterator attach support, and generated skeletons.

## Integration points
Connects real kernel dma-buf allocation APIs with BPF iterator traversal and map reporting.

## Risks
Device nodes are often unavailable in CI or containers, causing environment failures.

## Test/build signals
Success is finding both named buffers, finite iterator EOF, large output with many buffers, and map entries marked found.
