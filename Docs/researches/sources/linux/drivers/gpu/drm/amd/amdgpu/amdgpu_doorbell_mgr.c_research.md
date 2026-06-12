# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell_mgr.c

## Purpose
`amdgpu_doorbell_mgr.c` implements AMDGPU doorbell aperture helpers. It validates doorbell BAR availability, computes the kernel-reserved doorbell count, allocates/free kernel doorbell BOs, translates doorbell BO-relative indexes to BAR indexes, and provides 32-bit and 64-bit doorbell read/write helpers.

## Important APIs and Data Structures
- Public read/write APIs are `amdgpu_mm_rdoorbell()`, `amdgpu_mm_wdoorbell()`, `amdgpu_mm_rdoorbell64()`, and `amdgpu_mm_wdoorbell64()`.
- `amdgpu_doorbell_index_on_bar()` converts a doorbell BO GPU offset plus relative index and byte size into an absolute dword index in the BAR.
- `amdgpu_doorbell_create_kernel_doorbells()` allocates `adev->doorbell.kernel_doorbells` in `AMDGPU_GEM_DOMAIN_DOORBELL` and maps `adev->doorbell.cpu_addr`.
- `amdgpu_doorbell_init()` initializes `adev->doorbell.base`, `.size`, and `.num_kernel_doorbells`.
- `amdgpu_doorbell_fini()` frees the kernel doorbell BO and mapping.

## Control Flow
- Read/write helpers first honor `amdgpu_device_skip_hw_access()`. If hardware access is active, they check `index < adev->doorbell.num_kernel_doorbells`, then access `adev->doorbell.cpu_addr + index`; otherwise they log an out-of-aperture error.
- `amdgpu_doorbell_init()` returns early with no doorbells for pre-Bonaire/SI hardware, rejects an unset PCI BAR 2, calls `amdgpu_asic_init_doorbell_index()`, records BAR base and size, computes the reserved count as the smaller of BAR dwords and max assignment plus one, and adds an extra page for Vega10+ paging queue doorbells.
- `amdgpu_doorbell_create_kernel_doorbells()` page-aligns the reserved dword count, reserves an additional MES page, allocates the kernel BO, and updates `num_kernel_doorbells` to the final BO dword count.
- `amdgpu_doorbell_fini()` releases the kernel BO via `amdgpu_bo_free_kernel()`.

## Dependencies
- Depends on AMDGPU core device state, BO allocation/free helpers, ASIC-specific doorbell index initialization, PCI resource APIs, MMIO `readl`/`writel`, and atomic 64-bit accessors.
- Uses constants and structures declared in `amdgpu_doorbell.h`.
- Assumes BAR 2 is the doorbell aperture for supported ASICs.

## Integration Points
- Engine/ring code uses read/write helpers to notify hardware queues.
- MES uses `adev->mes.db_start_dw_offset`, which is set while allocating the extra page in `amdgpu_doorbell_create_kernel_doorbells()`.
- ASIC-specific setup must initialize `adev->doorbell_index.max_assignment` before the manager computes the kernel reservation.
- Doorbell BO allocation uses the AMDGPU memory manager through the `AMDGPU_GEM_DOMAIN_DOORBELL` domain.

## Risks
- Bounds checking depends on `num_kernel_doorbells` matching the mapped allocation; stale or wrong counts can reject valid writes or allow invalid offsets.
- 64-bit helpers cast the dword-addressed CPU pointer to `atomic64_t *`; index alignment must match qword doorbell assignments.
- `amdgpu_doorbell_index_on_bar()` converts a GPU byte offset to dword index and multiplies by rounded doorbell size, so callers must pass correct BO and doorbell width.
- BAR absence, zero reservation, or BO allocation failure prevents kernel doorbell use and can break ring setup.

## Test and Build Signals
- Build requires PCI resource helpers, AMDGPU BO functions, atomic64 access, and matching declarations from `amdgpu_doorbell.h`.
- Probe-time signals include `-EINVAL` for missing BAR 2 or zero assignments and error logs for failed kernel doorbell allocation.
- Runtime signals include no "reading/writing beyond doorbell aperture" errors, valid MES doorbell offset, and successful ring tests that write both 32-bit and 64-bit doorbells on appropriate ASICs.
