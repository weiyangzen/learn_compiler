# Research: sources/linux/drivers/net/ethernet/netronome/nfp/ccm_mbox.c

## Purpose
`ccm_mbox.c` implements the CCM control-message transport over the NFP netdev mailbox. It lets callers submit CCM packets in SKBs, batches compatible queued requests into mailbox TLVs, waits for firmware processing, copies matched replies back into the request SKB, and supports posted/asynchronous mailbox messages for contexts that cannot block on a direct call.

## Important APIs/data structures
The file's public entry points are `__nfp_ccm_mbox_communicate()`, `nfp_ccm_mbox_communicate()`, `nfp_ccm_mbox_post()`, `nfp_ccm_mbox_msg_alloc()`, `nfp_ccm_mbox_fits()`, and the allocation/cleanup helpers `nfp_ccm_mbox_alloc()`, `nfp_ccm_mbox_clean()`, and `nfp_ccm_mbox_free()`. Callers pass a prepared SKB and CCM type, and the mailbox layer owns freeing the SKB on most errors.

Per-message state is stored in `struct nfp_ccm_mbox_cmsg_cb` inside `skb->cb`. It tracks state (`QUEUED`, `NEXT`, `BUSY`, `REPLY_FOUND`, `DONE`), processing error, maximum request/reply length, expected reply length, and whether the message is posted. Queueing, wait, and workqueue state lives under `nn->mbox_cmsg`.

Firmware mailbox data is encoded as NFP mailbox TLVs: message TLVs, reservation TLVs for larger replies, and an end TLV. `nfp_ccm_mbox_max_msg()` derives the maximum usable message body from `nn->tlv_caps.mbox_len`.

## Control flow
Synchronous communication prepares the SKB with `nfp_ccm_mbox_msg_prepare()`, expands headroom if the maximum reply would not fit, assigns CCM header version/type/tag in `nfp_ccm_mbox_msg_enqueue()`, and queues the SKB under `nn->mbox_cmsg.queue.lock`. If the caller is not first, it waits until its SKB is done or marked as the next runner. The first runnable SKB calls `nfp_ccm_mbox_run_queue_unlock()`.

`nfp_ccm_mbox_run_queue_unlock()` selects up to `NFP_CCM_MBOX_BATCH_LIMIT` queued SKBs that fit in the mailbox, marks followers busy, locks the control BAR, writes request TLVs with `nfp_ccm_mbox_copy_in()`, triggers `nfp_net_mbox_reconfig(...TLV_CMSG)`, and either reads replies via `nfp_ccm_mbox_copy_out()` or marks the batch failed. Reply copy-out parses TLVs, finds the request by CCM tag, validates reply type and length, copies the reply into non-posted SKBs, marks all SKBs done, frees posted SKBs, schedules the next runner, and wakes waiters.

Posted communication uses `nfp_ccm_mbox_post()`. If the posted SKB becomes first and the BAR trylock succeeds, it writes the request and queues `wait_work` to wait for posted firmware completion; otherwise it marks the next runner and `runq_work` later drives the queue.

Timeout handling is careful: a timed-out SKB that is already busy remains owned by the runner, so `nfp_ccm_mbox_unlink_unlock()` waits for completion instead of unlinking it. Only a non-busy queued SKB may be removed.

## Dependencies
This file depends on `ccm.h` for CCM headers, tags, ABI version, and type/reply helpers; `nfp_net.h` and NFP mailbox constants for control BAR access and mailbox commands; SKB queues and wait queues from the kernel networking core; and NFP control BAR locking/reconfig helpers such as `nn_ctrl_bar_lock()`, `nfp_net_mbox_reconfig()`, `nfp_net_mbox_reconfig_post()`, and `nfp_net_mbox_reconfig_wait_posted()`.

## Integration points
Crypto TLS uses the CCM mailbox path for crypto reset/add/delete/update/resync commands. Other CCM clients can allocate SKBs via `nfp_ccm_mbox_msg_alloc()` and submit through the synchronous or posted API. The transport also integrates with firmware capability discovery through `nn->tlv_caps.mbox_cmsg_types`, `mbox_len`, and `mbox_off`.

## Risks
The correctness of batching depends on the SKB control buffer being exclusively available and on `max_len` matching the maximum request/reply footprint. Reply matching by tag protects against reordered TLVs, but duplicate or corrupt firmware tags can leave requests marked `-ENOENT`. Memory ordering is explicit around SKB data versus state transitions; changes to state handling need to preserve the `smp_wmb()`/`smp_rmb()` pairs. Posted messages are freed internally, so callers must not retain ownership. Queue pressure is bounded for non-critical messages, but critical messages bypass the qlen limit.

## Test/build signals
Build coverage requires the NFP driver objects that include CCM mailbox support. Runtime signals are warning paths for unsupported message types, oversized TLVs, wrong reply types/sizes, missing requests, timeouts, and posted-message failures. Useful functional tests would exercise single-request, batched requests, large reply reservation, timeout/unlink behavior, posted messages, and unsupported firmware TLV replies.
