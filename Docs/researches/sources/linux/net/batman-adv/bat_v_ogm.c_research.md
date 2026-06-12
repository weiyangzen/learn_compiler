# Research: sources/linux/net/batman-adv/bat_v_ogm.c

## Purpose
Implements the B.A.T.M.A.N. V OGMv2 engine: creation of local OGMs, per-interface aggregation and broadcast, receive-side parsing of aggregated OGM packets, originator/neighbor metric updates, route selection, forwarding, and OGM engine lifetime management.

## Important APIs/data structures
Key exported entry points are `batadv_v_ogm_init()`, `batadv_v_ogm_free()`, `batadv_v_ogm_iface_enable()`, `batadv_v_ogm_iface_disable()`, `batadv_v_ogm_aggr_work()`, `batadv_v_ogm_primary_iface_set()`, `batadv_v_ogm_orig_get()`, and `batadv_v_ogm_packet_recv()`. It manipulates `struct batadv_ogm2_packet`, `struct batadv_orig_node`, `struct batadv_neigh_node`, `struct batadv_orig_ifinfo`, `struct batadv_neigh_ifinfo`, `bat_priv->bat_v.ogm_buff`, `bat_priv->bat_v.ogm_wq`, and each hard interface's `bat_v.aggr_list`.

## Control flow
Initialization allocates a template OGM, sets packet fields and a randomized sequence number, and initializes delayed work. Periodic OGM work commits TT changes, appends TVLV containers, stamps sequence and TVLV length, clones the skb for each active lower hard interface, suppresses pointless broadcasts via `batadv_hardif_no_broadcast()`, and either queues or directly sends. Aggregation work flushes queued OGMs into a single skb. Receive handling validates BATMAN_V mode and management packet shape, walks all aggregated OGM2 records, drops self-originated or zero-throughput packets, requires an ELP-known hardif neighbor, updates metrics, processes TVLVs for new default-table OGMs, updates routes, and forwards only through the current best next hop with TTL and throughput penalties.

## Dependencies
Uses hard-interface state and broadcast suppression, hash/originator lookup and creation, route updates, send helpers, TT commits, TVLV append/process helpers, random/jiffies/workqueue APIs, RCU, krefs, spinlocks, and debug logging.

## Integration points
Algorithm hooks call the iface enable/disable/primary-set functions and packet receive handler. TVLV consumers receive OGM-contained metadata through `batadv_tvlv_containers_process()`. Route changes are pushed through `batadv_update_route()`. Interface lifecycle code starts/stops the per-interface aggregation worker.

## Risks
Correctness depends on lock discipline around `ogm_buff_mutex` and `aggr_list.lock`, accurate skb length validation for aggregates, reference balancing of orig/neigh/hardif objects, and avoiding route churn from stale sequence numbers. Throughput penalties and duplicate-forward suppression affect convergence and can silently reduce reachability if neighbor data is stale.

## Test/build signals
Compile requires BATMAN_V packet structures and all referenced batman-adv helpers. Runtime signals include debug logs for OGM send/receive, suppressed broadcasts, TTL expiry, route updates, and management TX/RX counters. Useful tests exercise aggregated OGM parsing, self/zero-throughput drops, sequence reset protection, TVLV processing, and interface enable/disable cleanup.
