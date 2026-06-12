# Research: sources/linux/drivers/gpu/drm/i915/gt/gen8_ppgtt.h

## Purpose
This header declares the gen8+ PPGTT creation entry point and a GGTT PTE encoder used by the i915 GTT subsystem.

## Important APIs/Data Structures
- `gen8_ppgtt_create(struct intel_gt *gt, unsigned long lmem_pt_obj_flags)` returns a new `i915_ppgtt`.
- `gen8_ggtt_pte_encode(dma_addr_t addr, unsigned int pat_index, u32 flags)` is declared for GGTT PTE encoding.
- Forward declarations keep the header narrow: `i915_address_space` and `intel_gt`.

## Control Flow
The header contains declarations only. Runtime flow is delegated to `gen8_ppgtt.c` for PPGTT setup and to the corresponding GGTT implementation for `gen8_ggtt_pte_encode()`.

## Dependencies
- Includes `<linux/kernel.h>` for kernel types and helpers.
- Uses `dma_addr_t`, `u64`, and `u32` types expected from kernel include context.

## Integration Points
- Included by gen8 PPGTT setup callers during GT/VM initialization.
- The PTE encoder declaration lets GGTT code share gen8 page-entry format knowledge without depending on the full PPGTT implementation.

## Risks
- The declaration-only contract means signature changes ripple into GT initialization and GTT code.
- `lmem_pt_obj_flags` is part of local-memory page-table allocation policy; callers must pass flags compatible with the GT and platform.

## Test/Build Signals
- Header guard prevents duplicate inclusion.
- Compile failures in callers are the primary signal for declaration drift.
