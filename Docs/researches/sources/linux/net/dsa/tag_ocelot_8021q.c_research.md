# Research: sources/linux/net/dsa/tag_ocelot_8021q.c

## Purpose
This file implements the Ocelot-family VLAN-based tagger using the shared `tag_8021q` format. It supports full VLAN-filtering bridge operation through switch TCAM behavior and defers selected management/PTP transmissions through a worker.

## Important APIs/Data Structures
- `struct ocelot_8021q_tagger_private` stores `ocelot_8021q_tagger_data` first and a `kthread_worker`.
- `ocelot_defer_xmit()` queues `felix_deferred_xmit_work` through the switch-provided work function.
- `ocelot_8021q_netdev_ops` registers `DSA_TAG_PROTO_OCELOT_8021Q`.

## Control Flow
- Connect allocates tagger-private data, starts a `felix_xmit` worker, and attaches it to `ds->tagger_data`.
- TX defers packets needing PTP rewrite or link-local handling; other packets get a VLAN tag containing priority and the standalone tag_8021q VID.
- RX decodes tag_8021q source switch/port, maps directly to the user netdev, and marks the packet as hardware-forwarded.
- Disconnect destroys the worker and frees private data.

## Dependencies
- Depends on `linux/dsa/8021q.h`, `linux/dsa/ocelot.h`, local `tag.h`, and `tag_8021q.h`.
- Requires switch-driver-provided deferred transmit callbacks in `ocelot_8021q_tagger_data`.

## Integration Points
- Uses `dsa_8021q_xmit()` and `dsa_8021q_rcv()` for wire tag handling.
- The deferred path calls into Felix/Ocelot switch code through `xmit_work_fn`.
- Promiscuous conduit mode is requested because CPU-facing VLAN/tag handling is switch-specific.

## Risks
- Deferred TX returns `NULL` after taking an skb reference, relying on `dsa_user_xmit()` ownership semantics.
- PTP-over-IP checksums are computed in software because deferred packets bypass normal conduit checksum offload.
- RX assumes tag_8021q provides precise source port and switch ID; bridge VBID fallback is not used here.

## Test/Build Signals
- Build signal is the `DSA_TAG_PROTO_OCELOT_8021Q` alias and successful references to tag_8021q helpers.
- Runtime tests should cover normal VLAN-tag TX/RX, link-local deferred TX, PTP rewrite deferred TX, worker setup/teardown, and checksum-partial deferred frames.
