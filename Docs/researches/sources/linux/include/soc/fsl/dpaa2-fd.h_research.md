# Research: sources/linux/include/soc/fsl/dpaa2-fd.h

## Purpose
Defines DPAA2 frame descriptor, scatter-gather entry, and frame-list entry layouts with inline accessors. These descriptors are the hardware-visible data model for enqueuing and dequeuing frames through DPAA2 accelerators.

## Important APIs/Data Structures
Core structures are `struct dpaa2_fd`, `struct dpaa2_sg_entry`, and `struct dpaa2_fl_entry`. Enums describe FD, SG, and FL formats. Inline helpers get/set address, length, buffer pool ID, format, offset, frame context, control flags, flow context, short-length state, and final-entry bits. Constants define masks/shifts for length, short length, offset, format, BPID, final flags, and FD control error/annotation bits.

## Control Flow
Drivers initialize descriptors by setting address, length, format, offset, BPID, control, and context fields, then pass them to DPAA2 I/O enqueue APIs. Dequeue paths read descriptors and SG/FL entries, interpret final flags and short-length encodings, and map control error bits back to driver status.

## Dependencies
Includes Linux byteorder and type headers, and relies on `dma_addr_t`, little-endian conversion helpers, and boolean support. The layouts are hardware ABI structures.

## Integration Points
Used by DPAA2 Ethernet, accelerator, and DPIO service code. It is included by `dpaa2-global.h` and `dpaa2-io.h`, making it the descriptor foundation for queue operations.

## Risks
Endian conversion is mandatory because descriptor fields are little-endian. Setters mask only the relevant fields, so callers must initialize descriptors before partial updates to avoid preserving garbage. Short-length flags change how length is decoded, and address/BPID/offset masks limit representable values.

## Test/Build Signals
Build signals include DPAA2 users compiling. Runtime signals include correct enqueue/dequeue descriptors, valid SG/FL chains with final bits, correct handling of short lengths and offsets, and error bits matching hardware-reported frame failures.
