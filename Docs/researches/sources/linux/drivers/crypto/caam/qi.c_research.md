# Research: sources/linux/drivers/crypto/caam/qi.c

## Purpose
This file implements the classic DPAA1 CAAM Queue Interface backend. It maps CAAM requests onto QMan frame queues, manages per-CPU response queues with NAPI, tracks congestion, and provides per-context request-queue lifecycle management.

## Important APIs/Data Structures
- Public APIs: `caam_qi_enqueue()`, `caam_drv_ctx_init()`, `caam_drv_ctx_update()`, `caam_drv_ctx_rel()`, `qi_cache_alloc()`, `qi_cache_free()`, `caam_qi_init()`.
- Private structs: `struct caam_napi`, `struct caam_qi_pcpu_priv`, `struct caam_qi_priv`.
- Queue/FQ helpers: `create_caam_req_fq()`, `empty_retired_fq()`, `kill_fq()`, `empty_caam_fq()`, `alloc_rsp_fq_cpu()`, `alloc_rsp_fqs()`, `init_cgr()`.
- Response/error callbacks: `caam_fq_ern_cb()` and `caam_rsp_fq_dqrr_cb()`.

## Control Flow
Controller probe calls `caam_qi_init()` when QI is present and QMan dependencies are ready. That function allocates a congestion group, per-CPU response FQs, dummy netdevs for NAPI contexts, and a small kmem cache for hot-path allocations, then registers a cleanup action. Per-session users call `caam_drv_ctx_init()` to create a DMA-mapped shared descriptor plus a request FQ bound to a chosen response CPU. Requests are submitted through `caam_qi_enqueue()`, which DMA-maps the two-entry compound scatter/gather table and retries `qman_enqueue()` on `-EBUSY`. Responses arrive through DQRR or ERN callbacks, which convert IOVA back to the original request, drop the context refcount, unmap the SG table, and invoke the caller callback. Descriptor updates swap request FQs carefully so in-flight requests can drain before the old queue is destroyed.

## Dependencies
- QMan/portal APIs from `soc/fsl/qman.h`.
- CAAM private state from `intern.h`, descriptor definitions from `desc.h`/`desc_constr.h`, and controller debug hooks from `debugfs.h`.
- Kernel per-CPU, NAPI, netdev, DMA, slab, and kthread facilities.

## Integration Points
- Enabled by `ctrl.c` when QI is present on non-DPAA2 hardware.
- Shared `struct caam_drv_ctx` / `struct caam_drv_req` contract is declared in `qi.h` and used by higher-level CAAM algorithm code.
- Congestion events feed the controller debugfs counter.

## Risks
- Request completion depends on IOVA-to-virtual translation via the controller IOMMU domain; a domain mismatch would break callback recovery.
- Queue retirement and descriptor update logic is complex and timing-sensitive.
- The backend retries busy enqueues but otherwise trusts QMan/portal availability and CPU affinity assumptions.

## Test/Build Signals
- Initialization logs `"Linux CAAM Queue I/F driver initialised"`.
- Congestion transitions are observable through debugfs and ratelimited debug logs.
- Successful QI-backed algorithm operation depends on this backend’s FQ and NAPI setup.
