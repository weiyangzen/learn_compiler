# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/flowring.h

## Purpose
Declares flow-ring data structures and APIs for msgbuf transmit queue management.

## Important APIs/data structures
`BRCMF_FLOWRING_HASHSIZE` is 512 and must remain a power of two. `BRCMF_FLOWRING_INVALID_ID` marks missing lookups. `struct brcmf_flowring_hash` maps MAC, FIFO, and ifidx to flowid. `enum ring_status` tracks CLOSED, CLOSING, and OPEN. `struct brcmf_flowring_ring` stores hash id, block state, status, and SKB queue. `struct brcmf_flowring` owns device pointer, hash table, ring pointer array, block lock, per-interface address modes, ring count, and TDLS peer list.

## Control flow
Msgbuf code attaches a flowring set with a ring count, looks up or creates rings for outgoing packets, opens them after firmware acknowledges creation, queues/dequeues SKBs, and deletes rings on peer or interface changes.

## Dependencies
Uses `ETH_ALEN`, `struct sk_buff`, `struct sk_buff_head`, `struct device`, `spinlock_t`, `BRCMF_MAX_IFS`, and `enum proto_addr_mode` from included driver/network headers.

## Integration points
Paired with `flowring.c`; used by msgbuf transport code and core queue-control paths.

## Risks
Exposed mutable structures allow callers to bypass lifecycle functions. The ring count is dynamic but hash size is fixed; invalid flow ids must be checked by callers.

## Test/build signals
Compile validation depends on msgbuf users. Runtime signals include correct flow id allocation, no SKB leaks on delete, and queue blocking/unblocking under high load.
