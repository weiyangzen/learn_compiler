# Research: sources/linux/drivers/accel/ivpu/ivpu_mmu_context.h

## Purpose
`ivpu_mmu_context.h` declares the per-context MMU page-table and VA-allocation structures for IVPU and exports the mapping/lifecycle API implemented in `ivpu_mmu_context.c`.

## Important APIs/data structures
- `IVPU_MMU_PGTABLE_ENTRIES` fixes each page-table level at 512 entries.
- `struct ivpu_mmu_pgtable` stores the root page-table DMA pointer plus shadow arrays for PUD/PMD/PTE page ownership.
- `struct ivpu_mmu_context` contains the mutex, `drm_mm` allocator, page-table storage, context ID, and `is_cd_valid` flag.
- Exported APIs cover context lifecycle, global/reserved context helpers, VA-node insertion/removal, mapping/unmapping scatter-gather tables, and RO conversion.

## Control flow
- The header is structural; it defines the state machine used by callers:
  initialize context, reserve VA nodes, map/unmap buffers, optionally mark pages RO, then tear the context down.
- The `is_cd_valid` field is the control bit that tells the implementation whether the context descriptor has been installed into the device MMU yet.

## Dependencies
- Includes `drm/drm_mm.h` because `struct drm_mm` is embedded directly.
- Forward-declares `struct ivpu_device`, `struct ivpu_file_priv`, and `struct ivpu_addr_range`.

## Integration points
- BO management and context/file-private code use this header to manage per-process address spaces.
- Device-global MMU code references `struct ivpu_mmu_pgtable` when programming context descriptors.
- PM and recovery flows eventually depend on context teardown and descriptor clearing defined by this interface.

## Risks
- The page-table shadow arrays make `struct ivpu_mmu_pgtable` large and pointer-rich; misuse or shallow copies would be unsafe.
- `struct ivpu_mmu_context` embeds a `drm_mm`, so callers must follow strict init/fini pairing.
- Exported map/unmap APIs assume the caller has already selected legal IVPU address ranges for the context.

## Test/build signals
- Build signal: this header must stay consistent with both `ivpu_mmu.c` and any BO/context code that allocates VA nodes.
- Validation is integration-heavy: successful mapping, reserved-context bring-up, and clean teardown all depend on the structure and API shapes declared here.
