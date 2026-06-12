# Research: sources/linux/drivers/crypto/hisilicon/hpre/hpre_crypto.c

## Purpose
Implements HPRE’s asymmetric crypto offload layer for the Linux crypto API. The file handles context setup, hardware request formatting, DMA buffer preparation, completion callbacks, fallback to software transforms when hardware or key parameters are unsupported, and registration of RSA, DH, and ECDH algorithms against a `struct hisi_qm`.

## Important APIs/Data Structures
- `struct hpre_ctx`: per-transform state containing the assigned queue pair, device pointer, key size, fallback flag, selected curve or CRT mode, and algorithm-specific DMA-backed key material.
- `struct hpre_asym_request`: per-request state containing source/destination buffers, one `struct hpre_sqe`, callback pointer, typed request union, error code, and optional timing data for debug counters.
- `hpre_ctx_init()`: acquires a QP from `hpre_create_qp()` and binds the request callback path.
- `hpre_msg_request_set()`, `hpre_hw_data_init()`, `hpre_send()`: build a submission queue entry, map or allocate DMA buffers, stamp the request tag, and submit through `hisi_qp_send()`.
- Completion path: `hpre_alg_cb()` dispatches to `hpre_rsa_cb()`, `hpre_dh_cb()`, or `hpre_ecdh_cb()` after `hpre_alg_res_post_hf()` validates the SQE done/error bits.
- Algorithm registration helpers: `hpre_register_rsa()`, `hpre_register_dh()`, `hpre_register_ecdh()`, and top-level `hpre_algs_register()` / `hpre_algs_unregister()`.

## Control Flow
Each transform init function allocates a software fallback transform first, sizes the request context to fit either HPRE or fallback state, and tries to allocate a hardware queue pair through `hpre_ctx_init()`. If no device is available, the transform remains usable in fallback mode.

For DH, RSA, and ECDH setkey/setsecret paths, the file validates parameter sizes, allocates coherent DMA buffers for hardware key material, and flips `ctx->fallback` on when the parameters exceed what HPRE supports. Operation entry points such as `hpre_rsa_enc()`, `hpre_rsa_dec()`, `hpre_dh_generate_public_key()`, `hpre_dh_compute_shared_secret()`, and the ECDH equivalents either forward to the fallback transform or build an HPRE SQE. Submission uses `hpre_send()`, which retries `-EBUSY` up to `HPRE_TRY_SEND_TIMES` while updating HPRE debug counters.

When the queue-manager callback fires, `hpre_alg_cb()` recovers the original request from the SQE tag and calls the request-type-specific completion helper. Those helpers verify hardware status bits, optionally account for overtime, copy output back from coherent buffers or unmap mapped SG data, update request output lengths, complete the Linux crypto request, and bump receive counters.

## Dependencies
- Linux asymmetric crypto APIs: `akcipher`, `kpp`, `rsa`, `dh`, `ecdh`, scatterwalk helpers, and DMA mapping APIs.
- `hpre.h` for SQE layout, opcodes, debug counters, and exported queue/capability helpers.
- Queue-manager submission/completion APIs such as `hisi_qp_send()` and `hisi_qm_free_qps()`.
- Software fallback algorithms provided by the generic crypto subsystem, allocated with `crypto_alloc_akcipher()` or `crypto_alloc_kpp()`.

## Integration Points
- Called from `hpre_main.c` through the `hpre_devices.register_to_crypto` and `unregister_from_crypto` hooks when an HPRE device appears or disappears.
- Depends on `hpre_create_qp()` from `hpre_main.c` to obtain queue pairs of either V2 or ECC/V3 type.
- Uses the HPRE debug counter arrays embedded in `struct hpre` to expose send/receive/busy/overtime statistics through HPRE debugfs.
- Exports crypto algorithms into the kernel crypto API with high priority (`HPRE_CRYPTO_ALG_PRI`) so hardware offload is preferred when available.

## Risks
- Correctness depends on exact SQE bit programming and DMA buffer formatting, especially for CRT RSA and ECC parameter packing.
- The fallback path is pervasive; bugs can hide in transitions between hardware and software handling rather than in one path alone.
- Several clear paths must securely zero or free DMA-backed private key material. Missing one would leak sensitive material.
- The send path retries `-EBUSY` in a tight loop and otherwise relies on asynchronous completion, so queue starvation or callback bugs can surface as hangs or inflated busy counters.

## Test/Build Signals
- Build success requires asymmetric crypto framework headers, HPRE shared declarations, and queue-manager APIs to match.
- Runtime signals include successful registration of RSA, DH, and ECDH algorithms only when `hpre_check_alg_support()` says the device supports them.
- Debugfs counters such as `send_cnt`, `recv_cnt`, `send_busy_cnt`, `send_fail_cnt`, and `over_thrhld_cnt` are direct health signals for this file’s request path.
- Functional validation should cover both hardware and fallback behavior, including unsupported key sizes, output-buffer-too-small (`-EOVERFLOW`) handling, and async completion under load.
