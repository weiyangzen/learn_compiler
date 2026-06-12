# Research: sources/linux/net/batman-adv/bat_iv_ogm.c

## Purpose
`bat_iv_ogm.c` implements the BATMAN IV routing algorithm using originator messages (OGMv1). It handles OGM generation, aggregation, forwarding, duplicate detection, transmission-quality calculation, route updates, neighbor/originator/gateway netlink dumps, and algorithm registration.

## Important APIs/Data Structures
Important structures include `struct batadv_ogm_packet`, `struct batadv_forw_packet`, `struct batadv_orig_node`, `struct batadv_orig_ifinfo`, `struct batadv_neigh_node`, and `struct batadv_neigh_ifinfo`. Algorithm state uses TQ ring buffers, real-bits windows, own-broadcast windows, delayed work, and `batadv_dup_status`. The exported init is `batadv_iv_init`, which registers the OGM receive handler and `BATMAN_IV` algorithm ops.

## Control Flow
Interface enable allocates an OGM buffer, randomizes seqno, initializes packet fields, and later scheduling emits own OGMs with TVLV data from the primary interface. Received skb packets pass `batadv_iv_ogm_receive`, which validates management headers, checks that BATMAN IV is active, then processes aggregated OGMs one by one. `batadv_iv_ogm_process` rejects self/echo/not-best packets, updates direct-link replies, creates originator state, and processes each outgoing interface. Per-outgoing processing updates sequence windows, calculates bidirectional TQ, updates neighbor ranking/routes, and queues forwarding when appropriate. Delayed work sends queued OGMs and reschedules own emissions.

## Dependencies
The file depends on BATMAN-adv core facilities: algorithm registry, bitarray sequence windows, gateway client, hard-interface state, hash/originator storage, routing updates, send queues, translation table commits, TVLV containers, debug logging, and generic netlink.

## Integration Points
It registers the `BATADV_IV_OGM` packet handler and the default `BATMAN_IV` algorithm. Its `batadv_algo_ops` supply interface enable/disable/update/primary hooks, neighbor comparison/dump, originator dump, and gateway selection/dump callbacks. Other BATMAN-adv subsystems consume route updates and TVLV reception generated here.

## Risks
Sequence-window and duplicate logic is subtle and directly affects routing loops and route churn. Aggregation must respect MTU, timing, direct-link compatibility, and packet count limits. TQ calculation mixes local bidirectionality, asymmetric penalty, hop penalty, and half-duplex penalties; small arithmetic changes alter routing behavior. Delayed work and RCU/kref usage must remain balanced during interface removal.

## Test/Build Signals
Build with BATMAN_ADV enabled and verify `BATADV_IV_OGM` handler registration. Runtime signals include periodic own OGM emission, aggregated receive processing, route creation and best-next-hop updates, duplicate/protected-window drops, gateway selection by TQ, netlink neighbor/originator/gateway dumps, and clean interface disable canceling delayed work and freeing OGM buffers.
