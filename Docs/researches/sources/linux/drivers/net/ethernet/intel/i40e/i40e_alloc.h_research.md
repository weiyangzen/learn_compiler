# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_alloc.h

## Purpose

`i40e_alloc.h` declares the i40e shared-code allocation interface. It provides small tracking structures for DMA-visible memory and ordinary virtual memory and exports allocation/free prototypes used by the driver shared code. The header does not implement allocation policy; it standardizes how allocated buffers are represented across i40e modules.

## Important APIs and Data Structures

- `struct i40e_dma_mem` stores DMA allocation metadata:
  - `va`: CPU virtual address.
  - `pa`: DMA bus address.
  - `size`: allocation size.
- `struct i40e_virt_mem` stores non-DMA allocation metadata:
  - `va`: CPU virtual address.
  - `size`: allocation size.
- `i40e_allocate_dma_mem(struct i40e_hw *hw, struct i40e_dma_mem *mem, u64 size, u32 alignment)` allocates DMA-capable memory associated with hardware context.
- `i40e_free_dma_mem(struct i40e_hw *hw, struct i40e_dma_mem *mem)` releases DMA memory and is expected to clear or invalidate the tracking fields in the implementation.
- `i40e_allocate_virt_mem(struct i40e_hw *hw, struct i40e_virt_mem *mem, u32 size)` allocates ordinary zeroed or driver-managed virtual memory depending on implementation.
- `i40e_free_virt_mem(struct i40e_hw *hw, struct i40e_virt_mem *mem)` releases ordinary virtual memory.

## Control Flow

The header defines a paired lifecycle: callers pass an `i40e_hw` context plus an empty tracking structure into an allocation function, consume the returned address and size, and later pass the same structure to the matching free function. DMA allocations additionally carry both CPU and device addresses, so users must preserve the `i40e_dma_mem` object until teardown.

No control flow is executed in this file. Its role is to make allocation callers independent from the concrete Linux allocator calls used in the implementation file.

## Dependencies

- Includes `<linux/types.h>` for fixed-width integer types and `dma_addr_t`.
- Forward-declares `struct i40e_hw`, avoiding a dependency on the full hardware structure definition in this small header.
- Depends on implementation elsewhere in the i40e source set to supply the declared functions.

## Integration Points

- Admin Queue rings, hardware contexts, or shared-code buffers can use `i40e_dma_mem` when firmware or device DMA engines need physical/DMA addresses.
- Temporary software buffers can use `i40e_virt_mem` when only CPU access is required.
- The `hw` parameter gives implementations access to device context for DMA mapping APIs and device-managed logging or error reporting.

## Risks

- Mixing DMA and virtual allocation/free pairs would corrupt memory ownership or leak device mappings.
- The `size` field is `u32` even though the DMA allocation API accepts `u64 size`; large allocations must be handled carefully by the implementation and callers.
- Alignment requirements are caller supplied for DMA memory; unsupported or incorrect alignment may cause firmware ring or descriptor failures.
- Because this header only declares prototypes, behavior such as zeroing, clearing fields on free, and allocation flags must be verified in the implementation before making stronger assumptions.

## Test and Build Signals

- Build signals include successful inclusion wherever `struct i40e_dma_mem` and `struct i40e_virt_mem` are used without requiring the full `i40e_hw` definition.
- Link-time success verifies that implementation objects provide all four declared functions.
- Runtime allocation failures should propagate as nonzero return values from the allocation functions.
- Memory debugging, DMA API debugging, and leak detection are the best signals for incorrect pairing or stale metadata in users of this interface.
