# Research: sources/linux/net/netfilter/nft_queue.c

## Purpose
`nft_queue.c` implements the nftables `queue` expression, which returns an `NF_QUEUE_NR()` verdict to hand packets to userspace nfqueue consumers. It supports fixed queue ranges, CPU fanout, hash-based fanout, bypass mode, and a dynamic queue number read from an nft register.

## Important APIs/Data Structures
`struct nft_queue` stores `sreg_qnum`, fixed `queuenum`, `queues_total`, and queue `flags`. The fixed path uses `nft_queue_eval()` and `nft_queue_init()`. The dynamic register path uses `nft_queue_sreg_eval()` and `nft_queue_sreg_init()`. `nft_queue_select_ops()` selects between those two operation tables. `jhash_initval` seeds `nfqueue_hash()` for multi-queue distribution.

## Control Flow
Netlink validation rejects rules that specify both fixed `NFTA_QUEUE_NUM` and `NFTA_QUEUE_SREG_QNUM`, requires one of them, and initializes the hash seed. Fixed initialization reads queue start, queue count, and flags, validates nonzero count and `u16` range, and records bypass/fanout flags. Register initialization parses a 32-bit queue-number source register and rejects CPU fanout because dynamic register mode already supplies a specific queue. Evaluation computes the queue number, applies fanout when configured, sets queue bypass if requested, and stores the final verdict in `regs->verdict.code`.

## Dependencies
The file depends on nf_tables expression registration, netlink attribute parsing, `nf_queue.h`, `nfqueue_hash()`, SMP CPU selection, and hook/family validation helpers.

## Integration Points
The expression registers as `"queue"` through `nft_register_expr()`. It integrates with nftables verdict processing by writing an nfqueue verdict into the verdict register. The validate hook limits use to IPv4, IPv6, inet, and bridge families on normal inet hooks; netdev is rejected because it lacks `okfn`.

## Risks
Queue fanout must avoid producing values beyond `U16_MAX`; initialization checks this for fixed ranges. Dynamic queue mode trusts a 32-bit register value and converts it through `NF_QUEUE_NR()`, so callers must ensure sensible register contents. CPU fanout can change distribution with CPU migration, while hash fanout depends on stable skb hashing. Bypass mode changes fail-closed behavior if no userspace listener exists.

## Test/Build Signals
Build requires nf_tables and nfqueue support. Tests should cover fixed queue, queue ranges, CPU fanout, hash fanout, bypass flag dumping, register-sourced queue numbers, invalid zero total, overflowed ranges, unsupported netdev family, and supported hook validation.
