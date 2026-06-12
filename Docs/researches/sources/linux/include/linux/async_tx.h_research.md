# Research: sources/linux/include/linux/async_tx.h

## Purpose
This header declares the async_tx API, which accelerates memory, XOR, RAID6 syndrome, validation, and recovery operations using dmaengine when available and synchronous fallbacks otherwise.

## Important APIs and Data Structures
`struct dma_chan_ref` tracks dmaengine channels in a shared pool with list, RCU, and reference count fields. `enum async_tx_flags` controls XOR destination handling, immediate ack, dependency fencing, and PQ XOR behavior. `struct async_submit_ctl` carries flags, dependency descriptor, completion callback, callback parameter, and scratch space. `addr_conv_t` is a union for address/page/DMA conversions. Helpers include `async_tx_issue_pending()`, `async_tx_find_channel()`, `async_tx_sync_epilog()`, and `init_async_submit()`. Operation APIs include `async_tx_submit()`, `async_xor()`, `async_xor_offs()`, `async_xor_val_offs()`, `async_memcpy()`, `async_trigger_callback()`, `async_gen_syndrome()`, `async_syndrome_val()`, RAID6 recovery helpers, and `async_tx_quiesce()`.

## Control Flow
Callers initialize `async_submit_ctl`, optionally point at a dependency descriptor, request an async operation, and receive a dma descriptor when hardware is used. `async_tx_issue_pending()` submits pending work to the channel. If DMA support or a suitable channel is unavailable, operation implementations can run synchronously and then call the callback through `async_tx_sync_epilog()`.

## Dependencies
It includes `linux/dmaengine.h`, `linux/spinlock.h`, and `linux/interrupt.h`. Behavior is controlled by `CONFIG_HAS_DMA`, `CONFIG_DMA_ENGINE`, `CONFIG_ASYNC_TX_CHANNEL_SWITCH`, and optional `CONFIG_ARCH_HAS_ASYNC_TX_FIND_CHANNEL`.

## Integration Points
The header integrates RAID, crypto/storage parity, memory copy offload, dmaengine channel selection, and asynchronous callback chaining. Architecture-specific channel selection may override the generic finder.

## Risks
Dependency chains and flags must match buffer relationships; wrong XOR destination flags can corrupt data. Scratch `scribble` storage must be sufficiently sized for implementations that need address conversion. DMA descriptors have ownership and ack rules, especially when `ASYNC_TX_ACK` is used. Stubbed paths return null channels or no-op pending calls on unsupported configurations.

## Test and Build Signals
Build signals include DMA and non-DMA configurations. Runtime tests should compare async and synchronous results for memcpy, XOR, PQ syndrome, validation, and RAID6 recovery, including dependency chains, callback invocation, and channel-switching cases.
