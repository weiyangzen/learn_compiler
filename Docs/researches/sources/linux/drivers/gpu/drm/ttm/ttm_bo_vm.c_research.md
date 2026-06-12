# Research: sources/linux/drivers/gpu/drm/ttm/ttm_bo_vm.c

## Purpose
This file implements default VM operations and CPU access helpers for mmaped TTM buffer objects. It handles fault-time reservation, GPU-idle waits, PTE insertion for TT or IO memory, dummy-page mapping during device removal, VMA open/close reference management, and debug-style BO access.

## Important APIs/Data Structures
Exported APIs include `ttm_bo_vm_reserve()`, `ttm_bo_vm_fault_reserved()`, `ttm_bo_vm_dummy_page()`, `ttm_bo_vm_fault()`, `ttm_bo_vm_open()`, `ttm_bo_vm_close()`, `ttm_bo_access()`, `ttm_bo_vm_access()`, and `ttm_bo_mmap_obj()`. The file defines `ttm_bo_vm_ops` with `.fault`, `.open`, `.close`, and `.access` callbacks.

## Control Flow
Fault handling first reserves the BO with retry-aware mmap-lock dropping, rejects non-mappable external TT pages, waits for in-flight move fences, reserves IO memory, computes BO page offsets, populates TT pages if not IO memory, adjusts page protection, and inserts one or more PFNs with prefaulting. If `drm_dev_enter()` fails, it maps a zeroed dummy page across the VMA. Access helpers reserve the BO, route system/TT memory through one-page kmap copies, and delegate other domains to driver `access_memory` if available. `ttm_bo_mmap_obj()` rejects COW mappings, installs default VM ops if needed, stores the BO pointer, and sets PFNMAP/IO/DONTEXPAND/DONTDUMP flags.

## Dependencies
The implementation depends on Linux VM fault APIs, mmap lock retry semantics, GEM object references, `drm_dev_enter()`, DRM managed cleanup, TTM IO reservation/mapping helpers, TT population, and driver optional `io_mem_pfn`/`access_memory` callbacks.

## Integration Points
This is the user mapping surface for TTM BOs. It integrates the BO core, resource bus mapping, TT page population, cache protection from `ttm_io_prot()`, and driver hot-unplug behavior.

## Risks
Fault paths are sensitive to mmap-lock and reservation-lock ordering. Returning the wrong VM fault code can cause SIGBUS, retry loops, or silent mapping failure. External imported pages are rejected unless explicitly mappable. Dummy-page fallback must not leak device memory after removal.

## Test/Build Signals
No direct KUnit tests in this subset exercise VM faults. Build coverage plus driver mmap tests are the main signals; `ttm_bo_access()` can be indirectly exercised by debug or driver paths.
