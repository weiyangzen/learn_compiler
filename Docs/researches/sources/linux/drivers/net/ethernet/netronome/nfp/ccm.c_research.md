# Research: sources/linux/drivers/net/ethernet/netronome/nfp/ccm.c

## Purpose
This file implements common control-message request/reply handling for NFP app firmware communication. It assigns message tags, sends requests on the app control channel, waits for matching replies, validates reply type/size, queues received replies, and releases tag contexts.

## Important APIs and Data Structures
Public APIs are `nfp_ccm_communicate()`, `nfp_ccm_rx()`, `nfp_ccm_init()`, and `nfp_ccm_clean()`.

`struct nfp_ccm` contains the app pointer, tag bitmap, next/last tag allocator cursors, an skb queue of received replies, and a wait queue.

Internal helpers are `nfp_ccm_all_tags_busy()`, `nfp_ccm_alloc_tag()`, `nfp_ccm_free_tag()`, `__nfp_ccm_reply()`, `nfp_ccm_reply()`, `nfp_ccm_reply_drop_tag()`, and `nfp_ccm_wait_reply()`.

`NFP_CCM_TAG_ALLOC_SPAN` limits outstanding requests to a quarter of the 16-bit tag space to avoid early tag reuse after timeout.

## Control Flow
`nfp_ccm_communicate()` locks the app control channel, allocates a tag, writes CCM ABI version/type/tag into the skb header, transmits with `__nfp_app_ctrl_tx()`, unlocks, waits for a reply, then verifies the reply type equals `__NFP_CCM_REPLY(type)` and optionally verifies exact reply length.

`nfp_ccm_wait_reply()` first polls briefly with `udelay(4)` for low-latency replies, then waits up to 5 seconds on the wait queue. On timeout or interruption it tries one final match and drops/frees the tag if still unmatched.

`nfp_ccm_rx()` validates minimum header length, locks the control channel, rejects messages with tags not currently allocated, queues valid replies, wakes waiters, and releases the lock.

Tag freeing clears the bitmap and advances `tag_alloc_last` over free contiguous tags to preserve a moving allocation window.

## Dependencies
It depends on `ccm.h` for ABI types/helpers, `nfp_app.h` for control-channel locking/transmit, `nfp_net.h` for logging through control datapath state, Linux bitops, skb queues, waits, delays, and error-pointer conventions.

## Integration Points
BPF control messages in `bpf/cmsg.c` use `nfp_ccm_communicate()` and route non-event replies to `nfp_ccm_rx()`. Other CCM users, including mailbox APIs declared in `ccm.h`, share the same ABI type space. App-specific control receive callbacks must decide whether a message is async or a CCM reply before calling `nfp_ccm_rx()`.

## Risks
The tag allocator is protected by the app control lock; callers must preserve that locking model. Timeouts free the tag, so a late firmware reply will be dropped as "no one is waiting"; this is intentional but can mask firmware slowness. `reply_size == 0` delegates size validation to callers, increasing responsibility in dynamic message users. `nfp_ccm_clean()` only warns on queued replies, so cleanup ordering must ensure no waiters/replies remain.

## Test/Build Signals
Build signals include correct linkage to app control transmit/lock helpers. Runtime tests should cover normal request/reply, wrong reply type, wrong fixed size, dynamic-size replies with caller validation, timeout handling, interrupted wait, late reply drop, tag-window exhaustion, and clean shutdown with empty reply queue.
