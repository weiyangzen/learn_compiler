# Research: sources/linux/drivers/net/ethernet/ti/k3-cppi-desc-pool.h

## Purpose
`k3-cppi-desc-pool.h` declares the public API for the TI K3 CPPI descriptor pool implemented in `k3-cppi-desc-pool.c`. It hides the pool internals behind an opaque `struct k3_cppi_desc_pool`.

## Important APIs/Data Structures
- Opaque `struct k3_cppi_desc_pool`.
- Creation functions `k3_cppi_desc_pool_create_name()` and convenience macro `k3_cppi_desc_pool_create()`.
- Lifetime function `k3_cppi_desc_pool_destroy()`.
- Address translation functions `k3_cppi_desc_pool_virt2dma()` and `k3_cppi_desc_pool_dma2virt()`.
- Descriptor allocation/free functions `k3_cppi_desc_pool_alloc()` and `k3_cppi_desc_pool_free()`.
- Introspection/accessor functions for available descriptors, descriptor size, CPU base address, and per-descriptor info.

## Control Flow
The header has no implementation. A consumer creates a pool for a device and descriptor count/size, allocates descriptors as needed, converts addresses for DMA submission/completion, optionally stores software metadata by descriptor index, frees descriptors, then destroys the pool during teardown.

## Dependencies
Includes Linux `device.h` and `types.h` for `struct device`, `size_t`, and `dma_addr_t`. The implementation requires DMA mapping and gen_pool support.

## Integration Points
This is meant for TI networking/DMA hardware drivers that need coherent CPPI descriptor storage. The API is exported GPL from the `.c` file and provides a small standalone utility independent from the ICSSM and NetCP code in this group.

## Risks
The opaque API does not expose bounds checking expectations: callers must pass pool-owned addresses and valid descriptor indexes. The macro creation helper passes `NULL` as the name, so users needing unique debug names should use `k3_cppi_desc_pool_create_name()`. Consumers must respect the rounded descriptor size reported by the pool rather than assuming their requested size is exact.

## Test/Build Signals
Header build validation comes from consumers including it with DMA types available. Functional signals are successful link against exported symbols and runtime descriptor accounting with no destroy-time leak warning.
