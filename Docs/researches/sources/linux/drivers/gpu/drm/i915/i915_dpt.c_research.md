# Research: sources/linux/drivers/gpu/drm/i915/i915_dpt.c

## Purpose
`i915_dpt.c` implements i915 Display Page Table support. It creates a display-owned address space backed by a GEM object containing Gen8-style PTEs, binds display VMAs into that page table, pins the DPT backing object into GGTT for display hardware, and exports callbacks through `intel_display_dpt_interface`.

## Important APIs/Data Structures
- `struct intel_dpt` embeds `struct i915_address_space vm` and stores the backing GEM object, pinned GGTT VMA, and iomapped PTE memory.
- Public helpers include `i915_dpt_to_vm()`, `i915_dpt_pin_to_ggtt()`, `i915_dpt_unpin_from_ggtt()`, and `i915_dpt_offset()`.
- Interface callbacks include `i915_dpt_create()`, `i915_dpt_destroy()`, `i915_dpt_suspend()`, and `i915_dpt_resume()`.
- VM operation callbacks include `dpt_insert_page()`, `dpt_insert_entries()`, `dpt_clear_range()`, `dpt_bind_vma()`, `dpt_unbind_vma()`, and `dpt_cleanup()`.

## Control Flow
1. Creation computes the DPT object size from framebuffer/object size, allocates backing storage from LMEM, stolen memory, or shmem fallback, sets uncached cache level, allocates `intel_dpt`, initializes an address space with `VM_CLASS_DPT`, and installs DPT-specific VM operations.
2. Binding encodes scatterlist DMA addresses as PTEs into the iomapped DPT object, sets page-size metadata, and marks both global and local bind flags because DPT has no aliasing PPGTT distinction.
3. Pinning takes runtime PM and increments display restore pending count, locks the backing object with ww locking, pins it into GGTT with optional mappable constraints, maps it with `i915_vma_pin_iomap()`, stores VMA/iomem, marks the object dirty, then releases PM/restore accounting.
4. Unpinning drops the iomap and VMA reference.
5. Suspend/resume delegate to GGTT VM suspend/resume helpers.
6. Destroy clears the object's DPT marker and drops the VM reference, eventually calling cleanup to put the backing object.

## Dependencies
- Uses display parent interface types, display core restore accounting, GEM internal/LMEM/stolen/shmem object allocation, GEM domain/cache-level helpers, GGTT pin/iomap helpers, and Gen8 PPGTT PTE encoding.
- Uses `i915_address_space_init()`, VM bind/unbind operations, and GGTT suspend/resume helpers.

## Integration Points
- Display code creates a DPT for framebuffer/address-space needs through `i915_display_dpt_interface`.
- DPT VMAs are identified by debugfs through `i915_vma_is_dpt()` and `vm->is_dpt`.
- GGTT pinning exposes the DPT backing page table to display hardware; `i915_dpt_offset()` reports its GGTT offset.

## Risks
- `dpt_clear_range()` is empty, so unbind does not scrub PTEs; callers must rely on lifecycle and overwrite behavior.
- `dpt_insert_entries()` intentionally ignores `PTE_READ_ONLY`; callers must prevent users from overriding read-only pages.
- Pinning error paths inside the ww loop must keep runtime PM and `pending_fb_pin` balanced.
- Backing object placement is hardware-sensitive: LMEM, stolen, and shmem fallback have different display reachability/performance characteristics.
- `dpt->obj->mm.dirty = true` is set after pin attempts; changes around dirty tracking can affect suspend/resume restoration.

## Test/Build Signals
- Build signal is successful display/i915 integration with DPT interface symbols.
- Runtime tests should create/destroy DPTs of implicit and explicit sizes, bind framebuffer VMAs, pin/unpin to GGTT with alignment, suspend/resume display, and inspect DPT VMAs via debugfs.
- Error-path coverage should include allocation failures, cache-level set failures, GGTT pin failures, and iomap failures.
