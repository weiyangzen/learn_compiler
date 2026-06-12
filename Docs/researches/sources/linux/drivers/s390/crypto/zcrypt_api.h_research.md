# Research: sources/linux/drivers/s390/crypto/zcrypt_api.h

## Purpose

This header declares the shared zcrypt API used by zcrypt device drivers, message-type handlers, and in-kernel consumers. It defines hardware type identifiers, request tracking constants, card and queue structures, operation callbacks, global lists, and exported functions for registration, CPRB send, status, RNG, and readiness waiting.

## Important APIs/Data Structures

`enum crypto_ops` indexes speed-rating and performance categories such as RSA modexp, CRT, RNG, and secure-key operations. `struct zcrypt_track` records retry state for avoiding the same queue after `-EAGAIN`.

`struct zcrypt_ops` is the message-type operation table: RSA modexp, RSA CRT, CCA CPRB, EP11 CPRB, RNG, module owner, variant, and name. `struct zcrypt_card` models an AP card with online state, type strings, RSA size limits, speed ratings, load, and request count. `struct zcrypt_queue` models a queue with online state, operations pointer, AP queue pointer, load, request count, and per-device reply message.

## Control Flow

The header does not implement dispatch, but its structures drive the control flow in `zcrypt_api.c`: cards contain queues, queues reference operation tables, and dispatch paths iterate `zcrypt_card_list` and each card's `zqueues`. The inline `z_copy_from_user()` and `z_copy_to_user()` switch between real user copies and kernel memory copies based on a userspace flag.

## Dependencies

The header depends on Linux atomics, s390 debug and zcrypt userspace ABI definitions from `<asm/zcrypt.h>`, and AP bus declarations from `ap_bus.h`. Constants such as `ZCRYPT_XFLAG_USERSPACE`, `ZCRYPT_XFLAG_NOMEMALLOC`, and `ZCRYPT_WAIT_BINDINGS_COMPLETE_MS` are consumed by pkey and zcrypt helper code.

## Integration Points

Card drivers use `zcrypt_card_alloc/register/unregister` and queue drivers use the corresponding queue functions declared here. Message-type modules register `struct zcrypt_ops`. Pkey EP11 and other in-kernel users call `zcrypt_send_cprb()`, `zcrypt_send_ep11_cprb()`, and `zcrypt_wait_api_operational()`.

## Risks

The card and queue structures expose mutable fields protected externally by `zcrypt_list_lock` and AP queue locks, so callers must follow locking rules. The inline copy helpers can copy kernel memory when `userspace` is false; passing the wrong flag can turn user pointers into unsafe kernel pointers or vice versa. Hardware type constants and max sizing must stay in sync with AP bus and userspace ABI expectations.

## Test/Build Signals

Build validates that all AP and zcrypt ABI types are available. Runtime evidence comes from successful registration of cards, queues, and message types; correct queue selection in `zcrypt_api.c`; exported CPRB helpers linking for pkey/CCA/EP11 code; and correct behavior of user versus kernel copy paths.
