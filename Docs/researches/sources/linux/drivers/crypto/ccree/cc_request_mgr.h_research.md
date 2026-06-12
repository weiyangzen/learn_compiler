# Research: sources/linux/drivers/crypto/ccree/cc_request_mgr.h

## Purpose
This header declares the request-manager interface used by CryptoCell engine code to submit descriptor sequences, run initialization sequences, process completions, and initialize or tear down the queue manager.

## Important APIs/Data Structures
- Submission APIs:
  - `cc_send_request`
  - `cc_send_sync_request`
  - `send_request_init`
- Lifecycle APIs:
  - `cc_req_mgr_init`
  - `cc_req_mgr_fini`
- Completion hook:
  - `complete_request`
- Includes `cc_hw_queue_defs.h`, making `struct cc_hw_desc` part of the public request-manager contract.

## Control Flow
- Engine code prepares a descriptor array, then calls either `cc_send_request` for asynchronous operation or `cc_send_sync_request` when it needs a blocking internal step such as key derivation or SRAM seeding.
- Driver initialization uses `cc_req_mgr_init` before any engine registration that may submit descriptors and uses `send_request_init` for early setup sequences.
- IRQ top-half code signals deferred completion handling through `complete_request`.

## Dependencies
- The declared functions depend on `struct cc_drvdata`, `struct cc_crypto_req`, `struct crypto_async_request`, and `struct cc_hw_desc`, with the first two supplied by other driver headers.

## Integration Points
- `cc_hash.c` is a direct consumer for both async request submission and sync internal helper sequences.
- `cc_sram_mgr.c` contributes descriptors later submitted through `send_request_init`.
- Driver probe and IRQ code outside this subset must wire the lifecycle and completion entry points correctly.

## Risks
- This header is small but central: signature drift breaks every engine.
- Because it exposes raw descriptor arrays, callers must know the exact sequence length and ownership rules; misuse surfaces as runtime queue corruption rather than compile-time errors.

## Test/Build Signals
- Build signal is strong because ccree engines include this header directly.
- Runtime signal is indirect through successful request submission, synchronous helper flows, and interrupt-driven completions.
