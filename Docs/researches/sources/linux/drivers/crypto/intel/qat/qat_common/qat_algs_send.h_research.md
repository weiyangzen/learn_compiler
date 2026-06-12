# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_algs_send.h

## Purpose
Defines the small shared request/backlog data structures and submission API used by multiple QAT algorithm front ends.

## Important APIs/data structures
Declares `struct qat_instance_backlog` with a spinlock and list head, and `struct qat_alg_req` with the firmware request pointer, target TX ring, originating async request, backlog pointer, and list node. Declares `qat_alg_send_backlog()` and `qat_alg_send_message()`.

## Control flow
This header contains no runtime logic. It standardizes the per-request metadata that service-specific request objects embed so the shared send code can either submit or backlog them.

## Dependencies
Depends on Linux crypto request types, lists, spinlocks, and the transport-layer ring type.

## Integration points
Included by symmetric, asymmetric, and compression request builders, plus the shared send implementation in `qat_algs_send.c`.

## Risks
Because `fw_req` is an untyped `u32 *`, callers must ensure the pointed object remains alive and correctly aligned until firmware completion. The generic structure is intentionally thin, so ownership and lifetime rules are implicit rather than encoded.

## Test/build signals
Build success across all algorithm front ends is the main signal. Runtime validation comes from correct backlog draining and request completion in the users of this shared structure.
