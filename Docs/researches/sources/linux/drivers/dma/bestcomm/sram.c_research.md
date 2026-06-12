# Research: sources/linux/drivers/dma/bestcomm/sram.c

## Purpose
This file implements a simple SRAM allocator used by the BestComm subsystem to place task descriptors, contexts, variable blocks, function descriptor tables, and buffer descriptor rings into on-chip SRAM.

## Important APIs/data structures
- Global `struct bcom_sram *bcom_sram`: singleton allocator state exported for inline helper use.
- `bcom_sram_init()`: discovers SRAM resource bounds from OF, requests/maps the memory region, creates an `rheap`, and initializes the allocator.
- `bcom_sram_cleanup()`: destroys the heap, unmaps SRAM, and releases the memory region.
- `bcom_sram_alloc()`: aligned allocation returning virtual and physical addresses.
- `bcom_sram_free()`: frees an allocation back to the region heap.

## Control flow
- `bcom_sram_init()` rejects double initialization, allocates the singleton state, translates the SRAM device-node resource, requests exclusive ownership of the region, ioremaps it, creates an rheap with 4-byte alignment, attaches either the whole SRAM range or subregions, and initializes the allocator spinlock.
- `bcom_sram_alloc()` acquires the spinlock, allocates an aligned offset from the rheap, releases the lock, then converts the offset into both physical and virtual addresses.
- `bcom_sram_free()` computes the offset from the base virtual pointer and returns it to the rheap under the spinlock.
- `bcom_sram_cleanup()` tears down the heap and mappings if the allocator was initialized.

## Dependencies
- OF address/resource helpers.
- `request_mem_region()` and `ioremap()` for ownership and mapping.
- `PPC_LIB_RHEAP` region heap API (`rh_create`, `rh_attach_region`, `rh_alloc_align`, `rh_free`, `rh_destroy`).
- Shared use by the BestComm core and task helpers.

## Integration points
- Initialized by `bestcomm.c` before engine setup.
- Exports symbols used by the generic BestComm core and any inline helper APIs in `<linux/fsl/bestcomm/sram.h>`.
- Provides the physical-address translation required because BestComm task structures must be visible to the DMA engine in SRAM.

## Risks
- The allocator is singleton/global and not interrupt-safe for callers that do not use an IRQ-safe wrapper; the file comment explicitly warns about this.
- `regaddr_p`/`psize` are currently forced to the whole-region path, so per-subregion DT support is effectively unused here.
- Incorrect pointer passed to `bcom_sram_free()` would produce a bogus offset into the region heap.

## Test/build signals
- Initialization emits explicit kernel error messages for duplicate init, invalid DT resources, region request failure, and ioremap failure.
- Exported singleton state `bcom_sram` is needed for inline helpers, which is a strong integration signal.
