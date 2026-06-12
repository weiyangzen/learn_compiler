# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_allocator.c

## Purpose
This file implements common mthca resource allocation utilities: bitmap ID allocation, sparse pointer arrays, and DMA-backed queue buffer allocation registered as memory regions.

## Important APIs/Data Structures
- `mthca_alloc`, `mthca_free`, `mthca_alloc_init`, and `mthca_alloc_cleanup` manage power-of-two ID spaces with reserved ranges.
- `mthca_array_get`, `mthca_array_set`, `mthca_array_clear`, `mthca_array_init`, and `mthca_array_cleanup` provide a lazily allocated array of pointers for resources such as CQ/QP lookup tables.
- `mthca_buf_alloc()` allocates either one coherent direct buffer or a page list, creates a DMA address list, and registers it with `mthca_mr_alloc_phys()`.
- `mthca_buf_free()` frees the optional MR and releases direct or page-list coherent memory.

## Control Flow
ID allocation scans from `last`, wraps by updating `top`, marks a bitmap bit, and returns the object number combined with the top bits. Sparse arrays allocate leaf pages only on first set and free them when their use count drops to zero. Queue buffer allocation chooses a direct coherent allocation for small buffers, otherwise allocates one coherent page per entry, then registers the resulting DMA list as an HCA-visible MR.

## Dependencies
- Uses Linux bitmap, spinlock, slab, coherent DMA, and page-allocation APIs.
- Relies on `mthca_dev.h` for allocator and buffer structures.
- Calls MR routines such as `mthca_mr_alloc_phys()` and `mthca_free_mr()`.

## Integration Points
- Used by CQ, EQ, QP, PD, UAR, AV, and multicast tables for numeric resource allocation.
- The sparse array backs event/completion lookup paths that map hardware numbers to software objects.
- CQ and EQ buffer allocation paths depend on the registered queue-buffer helper.

## Risks
- `mthca_alloc_init()` requires `num` to be a power of two; invalid limits fail early.
- Callers of the sparse array set/get/clear methods must serialize access as documented.
- DMA buffer teardown must match the allocation mode or coherent memory and MRs leak.
- `mthca_array_clear()` logs if the page reference count underflows, indicating caller lifetime bugs.

## Test/Build Signals
- Build signal is linkage from multiple mthca table implementations.
- Runtime signals include successful allocation/free churn for CQs, QPs, AVs, and queue buffers without bitmap exhaustion, sparse-array underflow logs, or DMA mapping failures.
