# Research: sources/linux/drivers/accel/habanalabs/common/command_buffer.c

## Purpose
- Implements HabanaLabs command-buffer allocation, optional MMU mapping, mmap exposure, handle-based lifetime management, and small kernel-side CB pooling.

## Important APIs/Data Structures
- MMU map lifecycle: `cb_map_mem()`, `cb_unmap_mem()`, `cb_fini()`, `cb_do_release()`.
- Mmap-backed allocation framework: `hl_cb_mmap_mem_alloc()`, `hl_cb_mmap_mem_release()`, `hl_cb_mmap()`, `cb_behavior`.
- Public APIs: `hl_cb_create()`, `hl_cb_destroy()`, `hl_cb_ioctl()`, `hl_cb_get()`, `hl_cb_put()`, `hl_cb_kernel_create()`, `hl_cb_pool_init()`, `hl_cb_pool_fini()`, `hl_cb_va_pool_init()`, `hl_cb_va_pool_fini()`.
- Main state flows through `struct hl_cb`, `struct hl_ctx`, per-context `cb_va_pool`, and per-device `cb_pool`.

## Control Flow
- `hl_cb_create()` validates device state and size, then allocates a mmap-managed CB buffer using `hl_mmap_mem_buf_alloc()` with behavior callbacks defined in this file.
- Allocation may reuse a preallocated kernel CB from the pool, allocate coherent DMA memory, or allocate from the internal CB pool, then optionally maps the CB into the device MMU using a per-context virtual-address pool.
- Destroy marks the handle as destroyed exactly once, drops the user-visible mmap handle, and lets remaining references keep the CB alive until use count reaches zero.
- The mmap-buffer release path removes debugfs state, unmaps MMU mappings if present, drops the context reference, and either returns pooled CBs to the pool or frees them permanently.

## Dependencies
- Depends on many Habana common subsystems exposed through `habanalabs.h`: MMU mapping, VA reservation, debugfs, context refcounting, device state checks, and mmap-buffer management.
- Uses generic allocators, coherent DMA allocation, and Linux VM plumbing.

## Integration Points
- This file is a core bridge between user IOCTLs and device-executable command buffers throughout the Habana driver.
- The kernel driver also consumes it directly through `hl_cb_kernel_create()` and the CB pool for latency-sensitive submission paths.

## Risks
- The code must coordinate user-visible handles, internal references, optional MMU mappings, and pooled-object reuse; lifetime bugs here would be severe.
- Kernel-context fast paths use `GFP_ATOMIC` and pooled CB reuse because submission can be latency-sensitive, so regressions could affect hot-path reliability.

## Test/Build Signals
- Build signals: successful linkage against MMU, VA allocator, mmap-buffer, and debugfs helper subsystems.
- Runtime signals: command buffers can be created, optionally mapped, queried for usage or device VA, destroyed while still in use without crashing, and reused from the pool for kernel submissions.
