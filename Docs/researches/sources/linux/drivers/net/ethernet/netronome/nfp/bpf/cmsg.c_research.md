# Research: sources/linux/drivers/net/ethernet/netronome/nfp/bpf/cmsg.c

## Purpose
This file implements BPF app control-message operations over the common NFP CCM channel. It allocates/free firmware BPF maps, performs map entry lookup/update/delete/get-first/get-next, maintains a small reply cache for lookup/iteration, computes control-message MTU requirements, and dispatches incoming BPF control messages or async perf events.

## Important APIs and Data Structures
Public APIs are `nfp_bpf_ctrl_alloc_map()`, `nfp_bpf_ctrl_free_map()`, `nfp_bpf_ctrl_update_entry()`, `nfp_bpf_ctrl_del_entry()`, `nfp_bpf_ctrl_lookup_entry()`, `nfp_bpf_ctrl_getfirst_entry()`, `nfp_bpf_ctrl_getnext_entry()`, `nfp_bpf_ctrl_cmsg_min_mtu()`, `nfp_bpf_ctrl_cmsg_mtu()`, `nfp_bpf_ctrl_cmsg_cache_cnt()`, `nfp_bpf_ctrl_msg_rx()`, and `nfp_bpf_ctrl_msg_rx_raw()`.

Firmware message formats come from `fw.h`: `cmsg_req_map_alloc_tbl`, `cmsg_reply_map_alloc_tbl`, `cmsg_req_map_free_tbl`, `cmsg_req_map_op`, `cmsg_reply_map_op`, and `cmsg_reply_map_simple`.

`struct nfp_bpf_map` provides `tid`, cache lock, cache generation, cache timeout, blocker count, and cached skb storage. `struct nfp_app_bpf` provides fixed or capability-derived `cmsg_key_sz`, `cmsg_val_sz`, and `cmsg_cache_cnt`.

## Control Flow
Map allocation builds an allocate request from the kernel `struct bpf_map`, sends `NFP_CCM_TYPE_BPF_MAP_ALLOC` through `nfp_ccm_communicate()`, maps firmware status to errno, and returns the firmware table id. Free sends `NFP_CCM_TYPE_BPF_MAP_FREE` and warns if the map may leak.

Entry operations are funneled through `nfp_bpf_ctrl_entry_op()`. It rejects high 32-bit flags, checks the per-map cache, allocates a request sized for the requested number of entries, fills key/value data, sends the chosen CCM operation, validates reply length/status/count, copies requested outputs, and updates or invalidates the cache.

Cache behavior is operation-dependent: update/delete block and invalidate; lookup/getnext can hit cache; getfirst/getnext can fill cache with up to `cmsg_cache_cnt` entries. A generation counter prevents stale fills from overwriting after blockers.

Receive dispatch first validates minimal message length. Async `NFP_CCM_TYPE_BPF_BPF_EVENT` messages go to `nfp_bpf_event_output()`. Other replies are handed to `nfp_ccm_rx()`. Raw receive only supports BPF events and logs other types.

## Dependencies
It depends on `ccm.h` for request/reply transport, `fw.h` for firmware ABI layouts and status codes, `main.h` for BPF app/map state, Linux skb allocation/lifetime helpers, timekeeping for cache expiry, and NFP app control-message allocation.

## Integration Points
`offload.c` calls these APIs through BPF map device operations. `main.c` registers `nfp_bpf_ctrl_msg_rx()` and `nfp_bpf_ctrl_msg_rx_raw()` as app control receive handlers. `nfp_bpf_event_output()` in `offload.c` consumes async perf-event messages. CCM tag matching and reply validation are delegated to `ccm.c`.

## Risks
The cache is small and time-limited, but concurrency around blockers/generation must stay correct to avoid stale map reads after update/delete. ABI v2 uses fixed 64-byte key/value slots while ABI v3 uses firmware capability sizes; mismatches corrupt entry packing. Reply length validation is intentionally strict when possible, but entry ops allow dynamic reply sizes and must derive `reply_entries` correctly on partial errors. Free-map failures only warn, so firmware resources may leak if CCM I/O fails.

## Test/Build Signals
Build signals include correct struct packing against `fw.h` and no missing BPF map ops. Runtime signals include offloaded map create/free, lookup/update/delete/get-next behavior, cache hits after getfirst/getnext, cache invalidation after update/delete, large key/value MTU sizing, malformed firmware replies, and async perf-event control messages.
