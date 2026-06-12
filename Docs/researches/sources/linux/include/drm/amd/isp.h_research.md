# Research: sources/linux/include/drm/amd/isp.h

## Purpose
This header declares AMD ISP buffer-management platform hooks for user and kernel buffers shared with GPU/ISP components.

## Important APIs and Data Structures
`struct isp_platform_data` stores private platform data. APIs allocate/free user buffers backed by dma-buf objects and allocate/free kernel buffers returning GPU and CPU addresses.

## Control Flow
An AMD ISP driver calls allocation helpers with a device and size or dma-buf reference, receives an opaque buffer object plus GPU/CPU mappings, uses the buffer for ISP work, and releases it through the matching free helper.

## Dependencies
The header depends on Linux integer types and `struct device`.

## Integration Points
AMD graphics/ISP integration code uses this interface to exchange buffers between user memory, kernel allocations, GPU address space, and ISP processing.

## Risks
Buffer lifetime, dma-buf ownership, GPU address validity, and CPU mapping cleanup must be paired correctly. Opaque buffer objects require callers to use the matching free API.

## Test and Build Signals
Signals include AMD ISP driver builds, user-buffer import/export tests, kernel-buffer allocation/free tests, DMA mapping validation, and leak checks on error unwind.
