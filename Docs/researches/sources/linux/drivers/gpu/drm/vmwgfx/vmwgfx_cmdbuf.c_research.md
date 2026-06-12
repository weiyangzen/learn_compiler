# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf.c

## Purpose
`vmwgfx_cmdbuf.c` implements the SVGA command-buffer manager. It allocates inline or pooled command buffers, submits them to hardware contexts, processes completion/error/preemption status, provides idle/flush operations, and manages an optional large command-buffer pool backed by coherent DMA memory or a MOB.

## Important APIs/Data Structures
- `struct vmw_cmdbuf_man` owns context queues, locks, wait queues, DMA pools, range allocator, current small-command buffer, optional pool mapping, and error work.
- `struct vmw_cmdbuf_context` tracks submitted, hardware-submitted, and preempted queues per command-buffer context.
- `struct vmw_cmdbuf_header` wraps the device `SVGACBHeader`, command memory, range node, DMA handle, size, reserved bytes, and inline-space flag.
- Public APIs include `vmw_cmdbuf_alloc()`, `vmw_cmdbuf_reserve()`, `vmw_cmdbuf_commit()`, `vmw_cmdbuf_cur_flush()`, `vmw_cmdbuf_idle()`, `vmw_cmdbuf_set_pool_size()`, `vmw_cmdbuf_remove_pool()`, create/destroy, IRQ thread, and header free.

## Control Flow
Small kernel submissions reserve into `man->cur` under `cur_mutex`; overflow, DX-context mismatch, or explicit flush submits the current buffer to context 0. Large or explicit buffers allocate a header plus inline DMA-pool storage or a range from the main pool. Submission writes the command-buffer address to SVGA command registers and moves headers through submitted and hardware-submitted queues. IRQ processing frees completed buffers, queues command-error buffers for workqueue recovery, and retains preempted buffers. Error work skips the offending command, preempts contexts, splices preempted buffers after restarted buffers, restarts contexts, and emits a replacement fence if needed.

## Dependencies
The file depends on vmwgfx BO and driver headers, TTM BOs, Linux DMA pools, PCI/DMA coherent allocation, DRM MM range allocation, workqueues, wait queues, spinlocks, and SVGA command-buffer/device-context command definitions.

## Integration Points
`vmwgfx_cmd.c` delegates command reservation/commit/flush to this manager when `dev_priv->cman` exists. The command-buffer pool can use `vmw_bo_create()` to allocate a MOB-backed command space. Interrupt handling calls `vmw_cmdbuf_irqthread()`, and device teardown calls idle/remove/destroy paths.

## Risks
The manager has several lock domains: `cur_mutex`, `space_mutex`, `error_mutex`, and `lock`; changing control flow risks deadlocks. Main-pool removal must happen before MOB memory management disappears. Error recovery mutates command pointers and lengths after parsing the failed command, so command description accuracy matters. Inline buffers bypass the range allocator and have separate free rules. The source snapshot includes an extra brace after allocation-error handling, which is a build-review signal.

## Test/Build Signals
Tests should cover inline and pooled allocations, interruptible allocation waits, current-buffer flush, idle timeout, command error recovery, preemption, pool removal, and MOB versus coherent-DMA pool setup. Build requires command-buffer SVGA capability definitions, DMA pool APIs, and DRM MM.
