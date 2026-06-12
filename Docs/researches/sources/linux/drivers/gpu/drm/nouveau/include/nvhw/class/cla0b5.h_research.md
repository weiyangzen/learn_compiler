# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/class/cla0b5.h

## Purpose
`cla0b5.h` defines the NVA0B5 copy/DMA class method interface. It describes source and destination physical memory modes, DMA launch options, transfer geometry, offsets, pitches, and component remapping controls.

## Important APIs/data structures
The class API is exposed as `NVA0B5_*` macros. `SET_SRC_PHYS_MODE` and `SET_DST_PHYS_MODE` choose local framebuffer, coherent system memory, or noncoherent system memory when physical addressing is used. `NVA0B5_LAUNCH_DMA` is the central command word: it encodes transfer type, flush, semaphore release, interrupt mode, source/destination layout, multi-line mode, remap enable, L2 bypass, virtual versus physical source/destination, and semaphore reduction operation.

Transfer address and shape are specified by upper/lower source and destination offsets, input/output pitch, input line length, and line count. Remap state consists of constant A/B and `SET_REMAP_COMPONENTS`, which chooses each destination component from source X/Y/Z/W, constants, or no-write, plus component size and source/destination component counts.

## Control flow
There is no C control flow. The hardware sequence is data-driven: program addressing mode, offsets, pitches, dimensions, optional remap constants/components, then write `LAUNCH_DMA` to start the transfer. The launch word determines whether the transfer is pipelined, synchronized by semaphores or interrupts, and whether it operates on single-line or multi-line data.

## Dependencies
The header has no includes and is protected by `_cla0b5_h_`. It relies on host method submission code to build packets, on memory-management code to provide correct virtual or physical addresses, and on synchronization code to provide semaphore addresses and expected interrupt behavior.

## Integration points
This file integrates with GPU copy-engine users that need memory copies, layout conversions, line-stride copies, or component remapping. It is also an integration point for memory residency decisions because source and destination target fields distinguish framebuffer and system-memory apertures.

## Risks
The launch word combines many independent controls, so bit packing mistakes can silently alter synchronization, addressing type, memory layout, or remap behavior. Physical mode must agree with source/destination type bits and actual addresses. Wrong pitch, line length, or line count can overrun buffers. Semaphore reduction fields overlap correctness and synchronization; using the wrong reduction or signedness can break waiters.

## Test/build signals
Builds validate only macro availability. Useful runtime tests include framebuffer-to-framebuffer, system-memory-to-framebuffer, and framebuffer-to-system-memory copies; pitch and block-linear layouts; multi-line transfers; remap-enabled copies; semaphore release; interrupt completion; and negative tests for invalid physical-mode/address combinations.
