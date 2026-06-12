# Research: sources/linux/samples/rust/rust_dma.rs

## Purpose
Exercise Rust DMA APIs using QEMU's `pci-testdev`.

## Important APIs/Data Structures
`DmaSampleDriver` owns a PCI device reference, a coherent DMA slice of `MyStruct`, and a pinned scatter-gather table over a `VVec<u8>`. It uses `DmaMask`, `Coherent`, `SGTable`, `DataDirection`, and `dma_read!`/`dma_write!`.

## Control Flow
Probe sets a 64-bit DMA mask, allocates coherent storage, writes known test values, creates a scatterlist table, and stores state. Drop verifies coherent values and logs DMA addresses from the SG table.

## Dependencies
Requires Rust, PCI support, and a `pci-testdev` device with Red Hat vendor ID and device ID `0x5`.

## Integration Points
Integrates Rust PCI driver registration, DMA mask programming, coherent allocation, and scatterlist mapping.

## Risks
The mask setup is marked unsafe and assumes no concurrent DMA allocation/mapping calls. Assertions in drop are sample-oriented and can warn or panic-like fail if data changes unexpectedly.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DMA`; probe and unload logs confirm DMA allocation and verification.
