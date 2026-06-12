# Research: sources/linux/drivers/accel/habanalabs/common/mmu/mmu.c

## Purpose
This file is the common MMU orchestration layer for the HabanaLabs driver. It does not implement one hardware page-table format itself; instead it selects the correct MMU backend for the active ASIC and page-table residency mode, exposes common map/unmap and translation helpers, and provides shared helpers for device-resident and host-resident page-table management.

## Important APIs and Data Structures
- `hl_mmu_init`, `hl_mmu_fini`, `hl_mmu_ctx_init`, `hl_mmu_ctx_fini`: lifecycle entry points for device-wide and per-context MMU setup and teardown.
- `hl_mmu_map_page`, `hl_mmu_unmap_page`, `hl_mmu_map_contiguous`, `hl_mmu_unmap_contiguous`: common mapping wrappers that normalize page size, choose DR/HR backends, and optionally flush PTE writes.
- `hl_mmu_va_to_pa`, `hl_mmu_get_tlb_info`: translation and page-table inspection helpers used by debug and fault-analysis paths.
- `hl_mmu_if_set_funcs`: dispatch table initializer that binds `hdev->mmu_func[]` to `mmu_v1`, `mmu_v2`, or `mmu_v2_hr` implementations based on `hdev->asic_type` and `asic_prop`.
- `struct hl_mmu_funcs`: backend vtable carrying `init`, `ctx_init`, `map`, `unmap`, `flush`, `get_tlb_info`, and HR-specific helpers.
- `struct hl_mmu_properties`: per-range MMU description (`page_size`, hop geometry, host-resident flag, table sizes).
- `struct pgt_info`: tracked page-table allocation metadata, including physical/shadow/virtual addresses and PTE reference count.
- `hdev->mmu_priv.dr` and `hdev->mmu_priv.hr`: shared private state for device-resident and host-resident page tables.

## Control Flow
- Initialization starts in `hl_mmu_init`, which skips work if `mmu_disable` is set, initializes `hdev->mmu_lock`, then calls DR and HR backend `init` hooks in order with rollback on HR failure.
- Per-context setup in `hl_mmu_ctx_init` similarly invokes DR then HR `ctx_init` hooks. Teardown mirrors this order via `hl_mmu_ctx_fini`.
- Mapping and unmapping start by classifying the virtual address (`hl_is_dram_va`), selecting `hl_mmu_properties` via `hl_mmu_get_prop`, then selecting the backend vtable by host residency. `hl_mmu_get_real_page_size` allows large requests to be decomposed into smaller hardware-supported pages.
- `hl_mmu_map_page` validates alignment, maps each subpage through the backend `map` hook, flushes once if requested, and rolls back already-mapped subpages on failure.
- `hl_mmu_unmap_page` walks subpages through the backend `unmap` hook and can defer flushing to the caller.
- `hl_mmu_map_contiguous` and `hl_mmu_unmap_contiguous` infer the correct MMU range from the VA interval and iterate pagewise.
- `hl_mmu_get_tlb_info` serializes backend page-table inspection with `hdev->mmu_lock`, and `hl_mmu_va_to_pa` reconstructs the final PA by combining the resolved PTE with the original VA offset.
- Prefetching is asynchronous: `hl_mmu_prefetch_cache_range` allocates a work item, takes a context reference, and queues `hl_mmu_prefetch_work_function`, which locks `mmu_lock`, calls the ASIC prefetch hook, then releases the context.
- The bottom half of the file is shared allocation logic. DR helpers maintain shadow page tables in kernel memory plus a genpool of physical HOP pages. HR helpers maintain coherent DMA-backed HOP pages in a genpool and hash them by physical address.

## Dependencies
- Includes `../habanalabs.h` for core driver types, ASIC function tables, MMU properties, context/device structures, and utility macros.
- Uses Linux kernel primitives: `mutex`, workqueues, `gen_pool`, DMA coherent allocation, hash tables, `kvcalloc`/`kvfree`, and memory barriers.
- Relies heavily on `hdev->asic_funcs` for hardware-specific operations: `mmu_get_real_page_size`, `scramble_addr`, `descramble_addr`, `mmu_invalidate_cache`, `mmu_invalidate_cache_range`, `mmu_prefetch_cache_range`, `write_pte`, `read_pte`.
- Emits tracepoints through `<trace/events/habanalabs.h>`.

## Integration Points
- `hl_mmu_if_set_funcs` ties this file to `mmu_v1.c`, `mmu_v2.c`, and `mmu_v2_hr.c`.
- DR helper functions are called directly by `mmu_v1` and `mmu_v2`; HR helper functions are consumed by `mmu_v2_hr`.
- `hl_mmu_get_tlb_info` and `hl_mmu_va_to_pa` feed diagnostics and probably fault-decoding/debugfs paths elsewhere in the driver.
- Cache invalidation and prefetch hooks integrate with ASIC-specific MMU/TLB hardware.
- Context lifecycle depends on ASID layout in `asic_prop` and on callers honoring the requirement that all contexts be freed before device MMU teardown.

## Risks
- `hl_mmu_ctx_init` rolls back HR context init failure by calling the DR device `fini` hook instead of the DR context `ctx_fini` hook, which is a teardown asymmetry and worth reviewing.
- `hl_mmu_map_page` logs misalignment with `dev_crit` but does not abort immediately; it relies on lower layers or hardware behavior afterward.
- Contiguous map/unmap helpers infer page size purely from VA range membership; malformed mixed-range requests fail with `-EINVAL`.
- DR and HR page-table lifetime is reference-counted by `num_of_ptes`; a missed `get_pte`/`put_pte` pair leaks or prematurely frees HOP tables.
- Prefetch work takes a context reference, but actual hardware access still depends on `hl_device_operational`; device reset races are mitigated but not eliminated.
- Host-resident flush is only a memory barrier, while device-resident flush forces a readback; correctness depends on the residency model matching the backend.

## Test/Build Signals
- The file is kernel-driver infrastructure with no self-tests. Validation signals come from successful kernel compilation, runtime tracing (`trace_habanalabs_mmu_map/unmap`, ELBI traces elsewhere), and error logs.
- Frequent defensive checks (`-EOPNOTSUPP`, `-EINVAL`, `-EFAULT`, `-ENOMEM`) indicate the expected failure surface for negative testing.
- The presence of rollback code in `hl_mmu_init`, `hl_mmu_ctx_init`, `hl_mmu_map_page`, `hl_mmu_hr_init`, and `hl_mmu_dr_init` suggests build confidence is not enough; runtime fault-injection around allocation failures would be valuable.
