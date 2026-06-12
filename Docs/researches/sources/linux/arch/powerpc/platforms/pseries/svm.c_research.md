# Research: sources/linux/arch/powerpc/platforms/pseries/svm.c

## Purpose
This file provides pseries secure-VM memory-sharing helpers. It forces SWIOTLB use for secure guests, exports encrypted/decrypted memory state transitions through Ultravisor share/unshare calls, and marks dispatch-trace-log pages as shared when needed.

## Important APIs/Data Structures
- `init_svm()`: early secure-guest setup for DMA/SWIOTLB behavior.
- `set_memory_encrypted()` / `set_memory_decrypted()`: page-range helpers that unshare or share pages with the host.
- `dtl_page_store[]`, `dtl_nr_pages`, and `dtl_cache_ctor()`: bookkeeping for shared dispatch-log pages.

## Control Flow
`machine_early_initcall(pseries, init_svm)` checks `is_secure_guest()`, forces persistent SWIOTLB usage, sets `SWIOTLB_ANY | SWIOTLB_FORCE`, and updates SWIOTLB memory attributes so the bounce buffer is host-shareable. Later callers can explicitly share or unshare arbitrary aligned page ranges through `set_memory_decrypted()` and `set_memory_encrypted()`. The dispatch-log cache constructor remembers which pages have already been shared and only calls `uv_share_page()` once per page.

## Dependencies
It depends on secure-guest detection, Ultravisor page-share APIs, SWIOTLB state, common confidential-computing attributes, and the DTL allocation path in `setup.c`.

## Integration Points
The main integration points are the generic memory-encryption APIs, SWIOTLB/DMA behavior for secure guests, and the DTL slab constructor path used when dispatch logs are allocated for stolen-time accounting.

## Risks
Secure guests require every DMA-capable device path to respect the forced SWIOTLB behavior; misconfiguration elsewhere can still break I/O. The memory share/unshare APIs require page alignment and do not validate deeper ownership semantics locally. The DTL shared-page store uses a fixed-size array derived from configured CPU count.

## Test/Build Signals
The early initcall is the build-time hook. Runtime validation is mostly environmental: secure guests should keep SWIOTLB enabled and be able to share/unshare pages successfully, while non-secure guests should see these helpers become no-ops.
