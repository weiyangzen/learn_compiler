# Research: sources/linux/drivers/infiniband/hw/hfi1/sdma_txreq.h

## Purpose

This header defines the transport-independent SDMA packet request container used by HFI1 send paths. It provides the canonical descriptor wrapper, the `struct sdma_txreq` layout embedded by verbs or PSM-specific request objects, status codes, and flags for urgent completion, AHG use, and VIP handling.

## Important APIs/Data Structures

- `NUM_DESC` is the number of descriptors embedded directly in each `struct sdma_txreq`; this source sets it to 6 to accommodate AHG descriptor consumption.
- `struct sdma_desc` stores two descriptor qwords plus optional pinning context and a non-sleeping `ctx_put` release callback.
- Status codes are `SDMA_TXREQ_S_OK`, `SDMA_TXREQ_S_SENDERROR`, `SDMA_TXREQ_S_ABORTED`, and `SDMA_TXREQ_S_SHUTDOWN`.
- Flags include `SDMA_TXREQ_F_URGENT`, `SDMA_TXREQ_F_AHG_COPY`, `SDMA_TXREQ_F_USE_AHG`, and `SDMA_TXREQ_F_VIP`.
- `callback_t` is the completion callback signature: `void (*)(struct sdma_txreq *, int)`.
- `struct sdma_txreq` contains the public `list` field plus private descriptor storage, coalesce buffer pointer, iowait pointer, completion callback, optional debug sequence number, packet length accounting, descriptor counters, AHG/coalesce indices, flags, and the inline descriptor array.
- `sdma_txreq_built()` returns whether any descriptors have been added.

## Control Flow

- Higher-level users allocate a larger request object with `struct sdma_txreq` as its first member so SDMA can treat it generically while the owner keeps protocol-specific fields.
- Initialization is performed by helpers in `sdma.h`, not in this header. Those helpers set descriptor pointers to the inline array, initialize the list head, set packet length counters, and prepare the first descriptor.
- Fragment-add helpers append `struct sdma_desc` entries. If more descriptors are needed, SDMA code can replace `descp` with a larger allocation and later restore it during cleanup.
- Submission APIs use `list` for wait lists or batch submission, then use `num_desc`, `next_descq_idx`, and descriptor qwords to track ring retirement.
- Completion code cleans mappings, frees coalesce/extended descriptor storage, invokes `complete`, and wakes iowait users based on `wait`.

## Dependencies

- The header assumes kernel list types are available before or through including headers.
- It references `struct iowait` but does not define it; SDMA implementation and send users provide that type.
- `CONFIG_HFI1_DEBUG_SDMA_ORDER` optionally adds sequence tracking used by `sdma.c`.
- Descriptor interpretation depends on masks and helpers defined in `sdma.h`.

## Integration Points

- `sdma.h` includes this header and provides the inline construction helpers for `struct sdma_txreq`.
- `sdma.c` uses every private field to submit, complete, clean, coalesce, pad, and account tx requests.
- Verbs tx request code embeds this structure and supplies completion callbacks for RC/UC/UD send paths.
- `ruc.c` and `rc.c` influence `flags` through AHG and VIP ACK paths before tx requests are submitted.

## Risks

- Although many fields are marked private by comments, this is a C struct with no enforcement. External users that modify counters or descriptor pointers can break cleanup and completion.
- Completion callbacks may run from interrupt, tasklet, or thread context, so callback implementations and `ctx_put` must not sleep unless the caller can prove context safety.
- `list` is reused by owners when the tx is not in flight. Reusing it while queued on SDMA wait/flush lists can corrupt lists.
- `NUM_DESC` is a performance and correctness tradeoff. Too small increases extension/coalescing; changing it affects memory footprint and AHG assumptions.
- `packet_len`, `tlen`, and `num_desc` must stay consistent. A tx with nonzero `tlen` is rejected by submission, and a tx with stale mappings can leak or double-unmap.

## Test/Build Signals

- Build signal: all embedding users must see the same `struct sdma_txreq` layout and callback signature.
- Construction signal: `sdma_txreq_built()` should transition from false to true after the first successful fragment add and back to false after cleanup.
- Completion signal: tests should verify all four status codes reach callbacks where expected.
- AHG signal: AHG copy/use flags should result in descriptor layouts that `sdma.c` can submit and clean correctly.
- Debug signal: with `CONFIG_HFI1_DEBUG_SDMA_ORDER`, sequence numbers should monotonically match submit and complete order.
