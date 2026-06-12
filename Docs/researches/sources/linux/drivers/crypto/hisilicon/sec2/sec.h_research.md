# Research: sources/linux/drivers/crypto/hisilicon/sec2/sec.h

## Purpose
`sec2/sec.h` is the internal shared header for the newer HiSilicon SEC2 driver stack. It defines the per-request, per-queue, per-transform, debug, and capability data structures that connect the SEC2 crypto implementation to the generic HiSilicon QM layer.

## Important APIs/Data Structures
- `struct sec_alg_res`: per-hardware-queue DMA buffers for private packet buffers, IVs, MAC output, and queue depth bookkeeping.
- `struct sec_hw_sge`, `struct sec_hw_sgl`, `struct sec_src_dst_buf`, `struct sec_request_buf`: SEC2 scatter-gather and inline-buffer layouts, sized for four SGE entries per SGL and 64-byte alignment.
- `struct sec_cipher_req`, `struct sec_aead_req`, `struct sec_req`: request-side state for skcipher and AEAD operations, including embedded SQEs (`sec_sqe` / `sec_sqe3`), fallback buffers, DMA mappings, and async completion linkage.
- `struct sec_req_op`: operation table abstracting request mapping, descriptor fill, send, callback, and process hooks; this is the main per-algorithm polymorphism point.
- `struct sec_auth_ctx`, `struct sec_cipher_ctx`, `struct sec_ctx`: transform-level contexts covering keys, IV sizing, fallback software transforms, selected queue sets, and queue-cycling policy.
- `struct sec_qp_ctx`: per-QP runtime state including `struct hisi_qp *`, request ID tracking via `idr`, queue-local resource buffers, request locks, and SGL pools.
- `struct sec_dev`, `struct sec_debug`, `struct sec_dfx`: device wrapper around `struct hisi_qm` plus debug counters and per-file debug nodes.
- `enum sec_cap_type`, `enum sec_cap_table_type`: capability keys used to interpret QM/device register tables and algorithm bitmaps.
- Declared helpers: `sec_create_qps()`, `sec_destroy_qps()`, `sec_get_alg_bitmap()`.

## Control Flow
- The header is declarative, but it outlines the SEC2 execution model:
- A `sec_ctx` owns one or more `sec_qp_ctx` queue contexts and selects request behavior through a `struct sec_req_op` vtable.
- Each request is represented by `struct sec_req`, which carries either cipher or AEAD-specific substate plus preallocated source/destination buffer storage.
- QP state tracks outstanding requests by ID and keeps queue-local DMA resources in `sec_alg_res` and hardware-SGL pools.
- Capability enums imply a startup path that queries QM/device registers and derives supported algorithms and RAS behaviors before enabling transforms.

## Dependencies
- Depends directly on `linux/hisi_acc_qm.h` and therefore on the shared QM infrastructure in `qm.c`.
- Includes `sec_crypto.h`, so this header expects SEC2 SQE formats and crypto-specific declarations from the SEC2 crypto implementation.
- Uses Linux crypto request types (`skcipher_request`, `aead_request`, `crypto_async_request`), `idr`, spinlocks, DMA addresses, and linked lists.

## Integration Points
- Bridges SEC2-specific crypto code to the generic QM subsystem via `struct hisi_qp`, `struct hisi_qm`, and SGL-pool abstractions.
- The `sec_req_op` table allows multiple algorithm families or hardware formats to share the same high-level request object while customizing buffer mapping and SQE submission.
- Fallback fields in `sec_auth_ctx` and `sec_cipher_ctx` show explicit integration with software crypto implementations when hardware support is incomplete or unsuitable.

## Risks
- The header mixes several layers of abstraction: hardware SQE storage, request lifecycle state, fallback software transforms, and capability bookkeeping. That increases coupling between `sec_main.c` and `sec_crypto.c`.
- `struct sec_req` contains unions for multiple SQE formats and buffer views; misuse of the active variant would be hard to catch at compile time.
- Capability enums encode both QM-level and SEC-core-level meanings, so callers must query the correct table index/type pairing to avoid silent misconfiguration.
- The small `SEC_SGE_NR_NUM` value suggests more frequent SGL chaining than the legacy SEC path, raising sensitivity to DMA/SGL pool correctness.

## Test/Build Signals
- The presence of both skcipher and AEAD request structures signals broader crypto coverage than the older SEC v1 header.
- Fallback transform pointers in both auth and cipher contexts show that runtime testing should validate hardware and software fallback paths.
- The declared QP-creation helpers and algorithm bitmap helper indicate this header participates in driver bring-up, capability filtering, and request hot paths rather than only static definitions.
