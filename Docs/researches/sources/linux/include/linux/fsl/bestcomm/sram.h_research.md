# Research: sources/linux/include/linux/fsl/bestcomm/sram.h

## Purpose
`sram.h` defines the SRAM allocator interface used by the BestComm engine for task tables and descriptors.

## Important APIs/Data Structures
`struct bcom_sram` records base physical address, virtual base, size, resource-heap handle, and lock. The global `bcom_sram` points to the allocator state. APIs include `bcom_sram_init()`, `bcom_sram_cleanup()`, `bcom_sram_alloc()`, `bcom_sram_free()`, and inline address translation helpers `bcom_sram_va2pa()` and `bcom_sram_pa2va()`.

## Control Flow
The BestComm core initializes SRAM from a device-tree node, allocates aligned regions for engine data, translates addresses for hardware programming, and frees allocations during teardown.

## Dependencies
It includes architecture resource heap/MMU headers and `linux/spinlock.h`.

## Integration Points
`bestcomm_priv.h` and the BestComm engine driver depend on SRAM allocation for hardware-visible task resources.

## Risks
Address conversion assumes the pointer lies inside the initialized SRAM range. Incorrect alignment or freeing can break hardware table access.

## Test/Build Signals
BestComm engine initialization, SRAM allocation/free stress, physical/virtual translation correctness, and cleanup paths provide coverage.
