# Research: sources/linux/drivers/dma/bcm-sba-raid.c

## Purpose
This file implements a Broadcom SBA RAID offload engine as a Linux DMAEngine provider. It exposes a single DMA channel backed by a mailbox channel to a Broadcom ring manager, and translates DMA interrupt, memcpy, XOR, and RAID PQ requests into SBA command messages.

## Important APIs/data structures
- `struct sba_device`: owns DT-derived hardware limits, mailbox client/channel state, DMAEngine device/channel objects, coherent command/response pools, request lists, and debugfs state.
- `struct sba_request`: per-operation object combining mailbox message state, DMA async descriptor state, chained-request tracking, and an inline SBA command array.
- `enum sba_request_flags`: tracks request lifecycle (`FREE`, `ALLOCED`, `PENDING`, `ACTIVE`, `ABORTED`) plus fence semantics.
- `sba_prep_dma_interrupt()`, `sba_prep_dma_memcpy()`, `sba_prep_dma_xor()`, `sba_prep_dma_pq()`: DMAEngine prep callbacks that allocate requests and fill SBA command messages.
- `sba_tx_submit()`, `sba_issue_pending()`, `sba_tx_status()`: submit/status path integrating the request lists with DMA cookies and mailbox progress.
- `sba_receive_message()`: mailbox completion callback that drives request retirement and DMA callbacks.

## Control flow
- `sba_probe()` allocates `struct sba_device`, determines SBA version from OF compatible strings, derives hardware limits, requests a mailbox channel, resolves the mailbox device, preallocates coherent response/command memory plus request objects, optionally creates debugfs entries, and registers a DMAEngine device.
- `sba_prealloc_channel_resources()` builds the free-list of `struct sba_request` objects and prebinds each request to coherent command slots and a response area.
- Prep callbacks split large transfers into request chains sized by `hw_buf_size`; PQ may use either a direct multi-source fast path or a slower single-source accumulation path when coefficients exceed native hardware limits.
- `sba_tx_submit()` assigns the cookie only to the first request in a chain, marks the whole chain pending, and leaves dispatch to `sba_issue_pending()`.
- `_sba_process_pending_requests()` moves requests from pending to active unless fenced, then emits mailbox messages with `mbox_send_message()`.
- `sba_receive_message()` gets the `struct sba_request` from mailbox context and calls `sba_process_received_request()`. Chained requests decrement `next_pending_count`; only when the chain reaches zero does the driver complete the DMA cookie, invoke callbacks, unmap the descriptor, run async dependencies, free all chained requests, and submit more pending work.
- `sba_remove()` unregisters the DMA device, tears down debugfs, frees coherent pools, drops the mailbox device reference, and releases the mailbox channel.

## Dependencies
- Linux DMAEngine core via `<linux/dmaengine.h>` and local `"dmaengine.h"` cookie/callback helpers.
- Broadcom mailbox infrastructure via `<linux/mailbox_client.h>` and `<linux/mailbox/brcm-message.h>`.
- RAID6 coefficient tables via `<linux/raid/pq.h>`.
- Debugfs, OF platform, coherent DMA allocation, and async_tx dependency helpers.

## Integration points
- Registers as platform driver `bcm-sba-raid` for `brcm,iproc-sba` and `brcm,iproc-sba-v2`.
- Uses the `mboxes` phandle as its transport to the Broadcom ring manager mailbox provider.
- Exposes DMA capabilities `DMA_INTERRUPT`, `DMA_MEMCPY`, `DMA_XOR`, and `DMA_PQ` to async DMA clients.
- Relies on mailbox-completion callbacks rather than direct register programming for request completion.
- Exports debug stats through a per-device debugfs directory with a `stats` seqfile.

## Risks
- Request pool exhaustion returns `NULL` and depends on mailbox peeking to recover; sustained backlog can stall higher layers.
- Chained completion hinges on every request eventually receiving a mailbox callback; missing completions strand the chain and its cookie.
- Fence handling is purely software list state; ordering bugs would serialize too much or allow dependency violations.
- PQ slow-path behavior depends on coefficient decomposition against `max_pq_coefs`; incorrect logic would silently corrupt parity output.
- `terminate_all` only frees pending requests immediately; active requests are marked aborted and rely on later mailbox completions for final reclamation.

## Test/build signals
- Builds as a platform DMA driver with `module_platform_driver(sba_driver)`.
- OF match table declares two hardware generations with different PQ limits.
- Debugfs statistics expose free/allocated/pending/active/aborted request counts, useful for runtime validation.
- Driver logs capability strings and mailbox binding information at probe time, and reports mailbox send/completion errors through `dev_err()`.
