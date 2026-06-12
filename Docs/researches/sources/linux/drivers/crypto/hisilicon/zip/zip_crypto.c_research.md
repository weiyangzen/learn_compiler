# Research: sources/linux/drivers/crypto/hisilicon/zip/zip_crypto.c

## Purpose
This file implements the Linux async compression interface for the HiSilicon ZIP accelerator. It allocates per-transform queue pairs, tracks in-flight requests, maps source/destination scatterlists into hardware SGLs, fills ZIP SQEs, handles hardware completions, and registers `deflate` and `lz4` async compression algorithms with fallback support.

## Important APIs/Data Structures
- `hisi_zip_register_to_crypto()` and `hisi_zip_unregister_from_crypto()` manage one-time algorithm registration across all available ZIP devices.
- `struct hisi_zip_ctx` is the per-transform state. It owns two queue contexts, one for compression and one for decompression, plus the SQE operations table and a fallback flag.
- `struct hisi_zip_qp_ctx` holds one hardware queue pair, a request cache/bitmap, an SGL pool, and the request type programmed into submitted SQEs.
- `struct hisi_zip_req` tracks one in-flight compression request, including the `acomp_req`, mapped source/destination hardware SGLs, DMA addresses, and owning queue context.
- `struct hisi_zip_sqe_ops` abstracts SQE word packing and completion parsing for the current ZIP descriptor format.
- `hisi_zip_acomp_deflate` and `hisi_zip_acomp_lz4` are the exported crypto algorithms.

## Control Flow
- Transform initialization starts in `hisi_zip_acomp_init()`. It creates queue pairs through `hisi_zip_ctx_init()`, allocates request bitmaps and request objects with `hisi_zip_create_req_q()`, creates shared SGL pools with `hisi_zip_create_sgl_pool()`, and attaches `hisi_zip_acomp_cb()` as the completion callback. If any of this fails, the context switches to pure fallback mode.
- Request submission enters `hisi_zip_acompress()` or `hisi_zip_adecompress()`. These create a request slot from the bitmap-backed request cache, then call `hisi_zip_do_work()`.
- `hisi_zip_do_work()` validates user buffers, maps source and destination scatterlists into hardware SGLs using `sgl.c`, fills a `struct hisi_zip_sqe`, updates debug counters, and sends the SQE with `hisi_qp_send()`.
- Completion lands in `hisi_zip_acomp_cb()`, which reconstructs the request pointer from the tag fields, checks completion status, unmaps source and destination SGLs, updates `acomp_req->dlen`, completes the async request, and releases the request slot back to the bitmap.
- Registration is capability-sensitive. `hisi_zip_register_deflate()` and `hisi_zip_register_lz4()` only register algorithms if the device capability bitmap indicates support.

## Dependencies
- Linux async compression API from `crypto/internal/acompress.h`.
- Shared HiSilicon QM request submission and queue allocation services.
- Shared HiSilicon SGL allocator/mapping support from `sgl.c`.
- ZIP core services from `zip_main.c`, especially `zip_create_qps()` and `hisi_zip_alg_support()`.

## Integration Points
- Integrates upward with the crypto API by exposing `deflate` and `lz4` acomp drivers.
- Integrates with `zip_main.c` for queue-pair provisioning and capability gating.
- Integrates with `zip.h` for SQE layout, device state, and error semantics.
- Uses software fallback through the `ACOMP_FBREQ_ON_STACK` path when hardware queue context creation fails or the transform explicitly falls back.

## Risks
- The request cache depends on bitmap accounting and on two SGL pool slots per request (`req_id << 1` and `req_id << 1 | 1`). Any mismatch between queue depth and pool sizing would corrupt descriptors.
- Completion reconstructs the request pointer from raw SQE words; descriptor format drift would turn into use-after-free or invalid-pointer behavior.
- The request path converts hardware send failures into `-EAGAIN`; callers must tolerate retry semantics rather than strict submission guarantees.
- Fallback is coarse-grained at the transform level once initialization fails, so one allocation failure permanently disables offload for that transform instance.

## Test/Build Signals
- Build signals include successful registration of `deflate` and `lz4` acomp algorithms when linked with the ZIP core.
- Runtime success signals include `send_cnt` and `recv_cnt` moving together, valid `acomp_req->dlen` updates, and clean completion status values.
- Runtime failure signals include “req cache is full,” SGL mapping failures, compression status logs from `hisi_zip_acomp_cb()`, and permanent fallback mode after init-time resource failure.

