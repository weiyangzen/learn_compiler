# Research: sources/linux/rust/kernel/dma.rs

## Purpose
`dma.rs` provides Rust abstractions for DMA-capable devices, coherent DMA allocations, DMA masks/attributes, data directions, debugfs export of DMA memory, and projected field read/write helpers.

## Important APIs/data structures
- `DmaAddress` aliases `dma_addr_t`.
- Trait `dma::Device` adds DMA mask and segment-size setup to bus devices.
- `DmaMask` safely constructs `DMA_BIT_MASK`-style values.
- `Attrs` and `attrs::*` represent `DMA_ATTR_*` flags with bit operations.
- `DataDirection` mirrors `enum dma_data_direction`.
- `CoherentBox<T>` is CPU-owned coherent memory before exposing the DMA address.
- `Coherent<T>` owns mapped coherent DMA memory with CPU pointer and DMA handle.
- `CoherentHandle` owns no-kernel-mapping coherent memory.
- Macros `dma_read!` and `dma_write!` perform projected volatile field access.

## Control flow
Device DMA setup calls C `dma_set_*` helpers and requires no concurrent DMA allocation/mapping. Coherent allocation calls `dma_alloc_attrs`, stores a refcounted device, CPU pointer, DMA handle, and attrs, then frees with `dma_free_attrs` in `Drop`.

`CoherentBox` wraps `Coherent` but withholds the DMA handle, allowing safe CPU deref/mut access until conversion into `Coherent`. `CoherentHandle` forces `DMA_ATTR_NO_KERNEL_MAPPING` and exposes only size and bus address. DebugFS binary reads from `Coherent<T>` via `UserSliceWriter::write_dma`.

## Dependencies
- Device contexts `Device<Bound>` and `Device<Core>`.
- C DMA mapping bindings: `dma_alloc_attrs`, `dma_free_attrs`, `dma_set_mask`, `dma_set_coherent_mask`, and related helpers.
- `KnownSize`, `AsBytes`, `FromBytes`, `ARef`, `UserSliceWriter`, and debugfs `BinaryWriter`.
- `ptr::project!` underlies the read/write macros.

## Integration points
- Bus device wrappers implement `dma::Device` when the bus supports DMA.
- Drivers allocate command buffers, descriptors, or hardware-only buffers through `Coherent`, `CoherentBox`, and `CoherentHandle`.
- DebugFS can expose coherent memory because `Coherent<T>` implements `BinaryWriter`.

## Risks
- The file notes a lifetime issue: DMA allocations may carry device resources that ideally need revocation on device unbind.
- `Coherent::as_ref`, `as_mut`, `field_read`, and `field_write` are unsafe because callers must coordinate hardware and CPU access.
- Dropping coherent memory requires the device to be halted from using the buffer.
- Zero-sized coherent allocations are rejected for typed `T`; zero-byte handles return `EINVAL`.
- Volatile access is used as a kernel-style data-race accommodation, not as full atomic synchronization.

## Test/build signals
- Compile tests should cover 32-bit/64-bit DMA address configurations and enum value const checks.
- Runtime tests need successful allocation/free, attrs propagation, no-kernel-mapping handles, and debugfs reads with offsets.
- Driver tests should validate mask setup occurs before allocations and that buffers are not freed while hardware can still DMA.
