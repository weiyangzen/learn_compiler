# Research: sources/linux/crypto/async_tx/async_tx.c

## Purpose
Provides the core submission and dependency-management logic for the async transaction API, including DMA-channel selection, dependency chaining, callback triggering, and synchronous quiescing helpers.

## Important APIs/data structures
- `__async_tx_find_channel()`: chooses a channel, preferring the dependency's channel when compatible.
- `async_tx_submit()`: main dependency-aware submit function.
- `async_trigger_callback()`: forces callback execution after dependencies complete.
- `async_tx_quiesce()`: waits for a descriptor to finish and clears the caller's pointer.
- Internal helper `async_tx_channel_switch()` and `enum submit_disposition`.

## Control flow
- When DMA engine support is enabled, module init acquires async DMA-engine references and logs initialization.
- `async_tx_submit()` attaches callback information to the new descriptor, then decides whether to append under the dependency lock, switch channels, or submit directly.
- If a channel switch is needed, `async_tx_channel_switch()` tries to insert an interrupt descriptor on the dependency channel; if not possible it blocks on completion and submits directly afterward.
- `async_trigger_callback()` creates or submits a callback-bearing interrupt-style dependency node so a callback runs only after the dependency chain completes.
- `async_tx_quiesce()` waits for the async transaction to finish and nulls the caller's descriptor pointer.

## Dependencies
- DMA-engine descriptor chaining and completion helpers.
- Async DMA-engine reference management when `CONFIG_DMA_ENGINE` is enabled.
- Generic async transaction control structures from `<linux/async_tx.h>`.

## Integration points
- Every helper in the `async_tx` directory builds on this file for submission semantics and dependency handling.
- Bridges high-level RAID/memcpy helpers with lower-level DMA descriptor capabilities.

## Risks
- Locking and dependency ownership are subtle; the code explicitly avoids circular locking between descriptor and channel locks.
- Channel-switch logic can fall back to polling/blocking if interrupt descriptors are unavailable, which changes latency behavior.
- Incorrect ack handling would corrupt dependency graphs or allow use-after-completion races.

## Test/build signals
- Build signal: core object selected by `CONFIG_ASYNC_CORE`.
- Runtime signal: exports `__async_tx_find_channel`, `async_tx_submit`, `async_trigger_callback`, and `async_tx_quiesce`.
- Init signal: logs `async_tx: api initialized (async)` when DMA-engine-backed async support is active.
