# Research: sources/linux/rust/kernel/scatterlist.rs

## Purpose

This file provides Rust abstractions for Linux scatter-gather tables used in DMA. It supports both borrowed `sg_table` access and owned SG tables built from page-backed Rust buffers, with automatic DMA unmapping and table cleanup.

## Important APIs and Data Structures

`SGEntry` wraps `struct scatterlist` and exposes `dma_address` and `dma_len`. `SGTable<T = Borrowed>` wraps `struct sg_table`, with `Borrowed` for external ownership and `Owned<P>` for Rust-managed backing pages. `DmaMappedSgt` represents an active DMA mapping, `RawSGTable` owns the C table allocation, and `SGTableIter` walks DMA entries.

## Control Flow

Borrowed tables enter through unsafe `SGTable::from_raw`. Owned construction gathers page pointers from `P: page::AsPageIter`, allocates an SG table with `sg_alloc_table_from_pages_segment`, maps it with `dma_map_sgtable`, and stores a devres-managed `DmaMappedSgt`. Drop order in `Owned` is deliberate: unmap first, free the SG table, then release backing pages. Iteration starts at `sgl`, counts `nents`, and advances with `sg_next`.

## Dependencies

The module depends on allocator helpers, `VmallocPageIter`, device binding state, `Devres`, `dma::DataDirection`, `ResourceSize`, page iteration traits, `ARef<Device>`, and C bindings for SG and DMA APIs.

## Integration Points

Drivers can create `SGTable<Owned<P>>` from buffers such as `VVec` and pass DMA addresses/lengths from `SGEntry` to hardware descriptors. C-provided tables can be exposed safely as borrowed `&SGTable` if the caller upholds lifetime and no-concurrent-mutation requirements.

## Risks

Owned table correctness depends on page pointers remaining valid for the table lifetime and DMA mapping lifetime matching the device. Iteration does not by itself prove entries remain DMA mapped if device unbind races with use. Zero-page inputs are rejected to avoid C-side null pointer behavior.

## Test and Build Signals

The file includes a construction example for `SGTable::new`. Build signals include successful pin initialization, generic page-iterator bounds, and availability of generated DMA/scatterlist bindings.
