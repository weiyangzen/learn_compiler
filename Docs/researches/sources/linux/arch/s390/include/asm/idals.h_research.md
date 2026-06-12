# Research: sources/linux/arch/s390/include/asm/idals.h

## Purpose
Supplies helpers for building and managing IDAL/IDAW-based DMA address lists used by s390 channel I/O when a single contiguous channel-data address is insufficient.

## Important APIs/data structures
Important helpers include `idal_is_needed()`, `idal_nr_words()`, `idal_create_words()`, `set_normalized_cda()`, and the `struct idal_buffer` family: `idal_buffer_alloc()`, `idal_buffer_free()`, `idal_buffer_array_alloc()`, `idal_buffer_set_cda()`, `idal_buffer_to_user()`, and `idal_buffer_from_user()`.

## Control flow
The typical flow is: detect whether the data spans a boundary that needs an IDAL, allocate IDAW storage if required, fill the words from DMA addresses, then attach the resulting pointer to a `struct ccw1`. The higher-level buffer helpers repeat that pattern for larger transfers, chunking across multiple pages or multiple CCW-sized buffers.

## Dependencies
Depends on DMA conversion helpers, channel-I/O types in `asm/cio.h`, slab/page allocation, and user-copy primitives. The design assumes s390 CCW semantics and DMA address-width helpers like `virt_to_dma64()`.

## Integration points
This is a utility layer for channel I/O drivers and any code constructing CCWs/TCWs that may cross addressing boundaries. The user-copy helpers suggest use in driver staging buffers as well as pure kernel DMA setup.

## Risks
The code mixes DMA address math, allocation, and CCW flag programming, so off-by-one calculations or wrong block-size assumptions can corrupt I/O descriptors. Resource cleanup also matters: `set_normalized_cda()` allocates transient IDAL state that must later be freed with `clear_normalized_cda()`.

## Test/build signals
Signals come from build coverage in CIO/driver code and from runtime I/O on buffers that cross IDA thresholds or require multi-buffer arrays. Faults would usually surface as device I/O errors rather than obvious local crashes.
