# Research: sources/linux/drivers/gpu/drm/imagination/pvr_mmu.h

## Purpose

This header exposes the PowerVR MMU interface used by VM, GEM, firmware setup, and job submission code. It defines the device page-size contract, the supported virtual address-space geometry, opaque MMU context types, and public map/unmap/flush functions implemented in `pvr_mmu.c`.

## Important APIs/Data Structures

- `PVR_DEVICE_PAGE_SIZE`, `PVR_DEVICE_PAGE_SHIFT`, and `PVR_DEVICE_PAGE_MASK` mirror the host `PAGE_SIZE`, `PAGE_SHIFT`, and `PAGE_MASK` and define the leaf mapping granularity used by the driver.
- `PVR_PAGE_TABLE_ADDR_SPACE_SIZE`, `PVR_PAGE_TABLE_ADDR_BITS`, and `PVR_PAGE_TABLE_ADDR_MASK` describe the 1 TiB device virtual address space supported by the current page-table layout.
- `struct pvr_mmu_context` and `struct pvr_mmu_op_context` are opaque types owned by `pvr_mmu.c`; callers can create, destroy, and pass them but cannot inspect internals from this header.
- `pvr_mmu_flush_request_all()` and `pvr_mmu_flush_exec()` provide device-wide MMU cache/TLB flush control.
- `pvr_mmu_context_create()`, `pvr_mmu_context_destroy()`, and `pvr_mmu_get_root_table_dma_addr()` manage the page-table root for a VM context.
- `pvr_mmu_op_context_create()`, `pvr_mmu_op_context_destroy()`, `pvr_mmu_map()`, and `pvr_mmu_unmap()` define the per-operation mapping API over a DMA `sg_table`.

## Control Flow

- A caller creates a long-lived `pvr_mmu_context` for a VM and passes its root DMA address into firmware-visible memory context state.
- For a bind/map operation, the caller creates a `pvr_mmu_op_context` with an `sg_table`, scatterlist offset, and mapping size, then calls `pvr_mmu_map()` with BO flags and a device virtual address.
- For an unbind/unmap operation, the caller creates an op context with no allocation size, calls `pvr_mmu_unmap()`, and destroys the op context to perform required synchronization and immediate flush.
- After page-table changes, callers or the op-context destroy path rely on `pvr_mmu_flush_exec()` to push accumulated MMU cache flush requests before dependent GPU work runs.

## Dependencies

- The header includes `<linux/memory.h>` for page-size macros and `<linux/types.h>` for fixed-width types and `dma_addr_t` consumers.
- It forward-declares `struct pvr_device`, `struct pvr_vm_context`, and `struct sg_table` to keep inclusion lightweight.
- `PVR_PAGE_TABLE_ADDR_SPACE_SIZE` uses `SZ_1T`, and `PVR_PAGE_TABLE_ADDR_BITS` uses `__ffs()`, so the header depends on Linux bit/size macro availability through included kernel headers.

## Integration Points

- VM context code uses the MMU context lifecycle and address-space constants to validate hardware virtual-address-space feature values.
- GEM/VM bind code passes pinned scatter-gather tables and buffer flags into the mapping API.
- Firmware context initialization consumes the root table DMA address to let firmware/GPU resolve device virtual addresses.
- Job submission and unmap paths integrate with the flush API to ensure page-table writes are visible before the GPU uses or reuses mappings.

## Risks

- The device page size is tied directly to CPU `PAGE_SIZE`; platforms with unsupported host page sizes are rejected by implementation-side compile checks.
- The 1 TiB virtual-address-space constants are a hard contract. Hardware advertising a different virtual address width requires broader implementation changes, not just header edits.
- Opaque context ownership must be followed carefully: destroying an MMU context while operation contexts or VM users still reference it would leave dangling page-table state.
- `pvr_mmu_op_context_create()` takes both `sgt_offset` and `size`; callers must pass page-aligned values where required because the header does not enforce alignment.

## Test/Build Signals

- Build signal: all consumers should compile without requiring private `pvr_mmu.c` structures, confirming the opaque API boundary is sufficient.
- VM setup signal: `PVR_PAGE_TABLE_ADDR_SPACE_SIZE` should match the device feature value checked by VM context creation.
- Mapping signal: valid page-aligned map and unmap calls through this API should succeed and request the appropriate MMU flushes.
- Negative tests should cover invalid alignment, out-of-range virtual addresses in higher layers, null or malformed scatter-gather inputs, and use after context teardown.
