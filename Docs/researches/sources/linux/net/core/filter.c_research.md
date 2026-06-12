# Research: sources/linux/net/core/filter.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2853263888a1_0001: lines 1-9866
- chunk_8e08d73a414f_0002: lines 9867-12622

## Synthesized Findings

### chunk_2853263888a1_0001 lines 1-9866

# Chunk Research: chunk_2853263888a1_0001

Source path: `sources/linux/net/core/filter.c`  
Line range: 1-9866

## Scope And Purpose

This chunk covers the beginning through most of `net/core/filter.c`, the Linux networking BPF implementation file. It spans classic socket filter ingestion and conversion, socket filter attachment/lifetime, skb and XDP helper implementations, redirect machinery, tunnel and FIB helpers, socket option helpers, socket lookup helpers, helper prototype dispatch for many BPF program types, and the first part of verifier context access validation/conversion. The chunk ends inside `bpf_convert_ctx_access()`, so the final `__sk_buff` field conversion table continues in a later chunk.

## APIs And Entry Points

- User/kernel classic filter setup:
  - `copy_bpf_fprog_from_user()` copies compat or native `sock_fprog` metadata from a `sockptr_t`.
  - `bpf_prog_create()`, `bpf_prog_create_from_user()`, and `bpf_prog_destroy()` create unattached classic filters and convert/JIT them as needed.
  - `sk_attach_filter()`, `sk_attach_bpf()`, `sk_reuseport_attach_filter()`, and `sk_reuseport_attach_bpf()` attach classic or eBPF programs to sockets or reuseport groups.
  - `sk_filter_trim_cap()` runs cgroup ingress, LSM receive hooks, and a socket filter, then trims or rejects the skb.

- Classic BPF conversion and verification:
  - `bpf_check_classic()`, `check_load_and_stores()`, `chk_code_allowed()`, and `bpf_check_basics_ok()` validate cBPF instructions, jump targets, memory-cell initialization, and final return instruction.
  - `bpf_convert_filter()` translates cBPF to eBPF in length and remap passes, using `convert_bpf_extensions()` and `convert_bpf_ld_abs()`.
  - `bpf_migrate_filter()` reallocates and converts non-JIT classic filters to eBPF interpreter format.

- skb helpers:
  - Load/store: `bpf_skb_load_bytes()`, `bpf_skb_load_bytes_relative()`, `bpf_flow_dissector_load_bytes()`, `bpf_skb_store_bytes()`, plus cBPF load helper variants.
  - Checksum and hash: `bpf_l3_csum_replace()`, `bpf_l4_csum_replace()`, `bpf_csum_diff()`, `bpf_csum_update()`, `bpf_csum_level()`, `bpf_get_hash_recalc()`, `bpf_set_hash_invalid()`, `bpf_set_hash()`.
  - Packet shape: `bpf_skb_pull_data()`, `bpf_skb_vlan_push()`, `bpf_skb_vlan_pop()`, `bpf_skb_change_proto()`, `bpf_skb_change_type()`, `bpf_skb_adjust_room()`, `bpf_skb_change_tail()`, `bpf_skb_change_head()`, and sk_skb variants.
  - Redirect: `bpf_clone_redirect()`, `bpf_redirect()`, `bpf_redirect_peer()`, `bpf_redirect_neigh()`, and `skb_do_redirect()`.
  - Metadata and tunnel state: `bpf_skb_get_tunnel_key()`, `bpf_skb_get_tunnel_opt()`, `bpf_skb_set_tunnel_key()`, `bpf_skb_set_tunnel_opt()`, `bpf_skb_get_xfrm_state()`.
  - Cgroup/socket metadata: cgroup class/id helpers, socket cookie, netns cookie, socket uid, route realm.

- XDP helpers:
  - Buffer access and mutation: `bpf_xdp_get_buff_len()`, `bpf_xdp_adjust_head()`, `bpf_xdp_adjust_tail()`, `bpf_xdp_adjust_meta()`, `bpf_xdp_load_bytes()`, `bpf_xdp_store_bytes()`, `bpf_xdp_pointer()`, and `bpf_xdp_copy_buf()`.
  - Redirect flow: `xdp_do_flush()`, `xdp_do_check_flushed()`, `xdp_master_redirect()`, `xdp_do_redirect()`, `xdp_do_redirect_frame()`, `xdp_do_generic_redirect()`, `bpf_xdp_redirect()`, `bpf_xdp_redirect_map()`.
  - Event output: `bpf_xdp_event_output()` and `bpf_xdp_output_proto`.

- sk_msg and sock_ops helpers:
  - `bpf_msg_apply_bytes()`, `bpf_msg_cork_bytes()`, `bpf_msg_pull_data()`, `bpf_msg_push_data()`, and `bpf_msg_pop_data()` mutate `sk_msg` scatter-gather layout.
  - `bpf_sock_ops_setsockopt()`, `bpf_sock_ops_getsockopt()`, `bpf_sock_ops_cb_flags_set()`, `bpf_sock_ops_load_hdr_opt()`, `bpf_sock_ops_store_hdr_opt()`, and `bpf_sock_ops_reserve_hdr_opt()` expose TCP sock_ops controls and TCP header option access.

- Routing and socket lookup:
  - `bpf_xdp_fib_lookup()`, `bpf_skb_fib_lookup()`, `bpf_skb_check_mtu()`, and `bpf_xdp_check_mtu()` wrap IPv4/IPv6 FIB and MTU checks.
  - `bpf_sk_lookup_tcp()`, `bpf_sk_lookup_udp()`, `bpf_skc_lookup_tcp()`, TC-specific, XDP-specific, and sock_addr-specific lookup variants share `sk_lookup()`, `__bpf_skc_lookup()`, and `__bpf_sk_lookup()`.
  - `bpf_sk_release()` releases refcounted sockets returned by lookup helpers.

- Helper prototype and verifier integration:
  - `*_func_proto()` dispatchers expose helper prototypes per program type: socket filter, cgroup skb, TC cls/act, XDP, sock_ops, sk_msg, sk_skb, flow dissector, LWT, LWT xmit, LWT seg6local, sock filter, and sock_addr.
  - `*_is_valid_access()` functions validate context field reads/writes and set verifier register types for packet, socket, and flow-key pointers.
  - `bpf_helper_changes_pkt_data()` lists helpers that invalidate prior packet pointer checks.
  - `bpf_noop_prologue()`, `bpf_unclone_prologue()`, `tc_cls_act_prologue()`, `sk_skb_prologue()`, and `bpf_gen_ld_abs()` generate verifier/JIT prologue or load-abs instruction sequences.

## Control Flow

Classic filter flow starts with user copying/allocation, basic validation, optional subsystem transform, JIT attempt, and fallback migration to eBPF. `bpf_convert_filter()` performs a calculation pass, then remapping passes because expanded instruction lengths affect jump offsets. It emits a cBPF prologue resetting A/X and preserving `CTX`; if absolute/indirect packet loads are present, it caches skb data/head length into callee-saved registers.

Socket filter execution in `sk_filter_trim_cap()` rejects pfmemalloc misuse, runs cgroup and security hooks, then under RCU executes the attached filter with `skb->sk` temporarily set. A zero return or trim failure maps to socket-filter drop reason.

skb mutation helpers follow a repeated pattern: validate flags, bounds, protocol, and access mode; ensure writability or unclone/cow as needed; perform skb layout/checksum/GSO/tunnel updates; call `bpf_compute_data_pointers()` when verifier-visible packet pointers may have changed. `bpf_helper_changes_pkt_data()` mirrors these invalidation semantics for the verifier.

Redirect control flow is split between helper-time intent recording and later datapath execution. TC-style `bpf_redirect*()` stores target and flags in per-CPU `bpf_redirect_info`; `skb_do_redirect()` consumes and clears that state, resolves devices, handles peer redirect, neighbour redirect, or normal ingress/egress forwarding. XDP redirect similarly stores state, and `xdp_do_redirect()` / `xdp_do_generic_redirect()` enqueue to devmap, cpumap, xskmap, or ifindex paths; drivers must call `xdp_do_flush()` before NAPI completion.

sk_msg helpers traverse and edit the ring of scatterlist elements. Pull may linearize multiple elements into a new compound page. Push inserts a zeroed page-backed region and shifts ring entries as needed. Pop removes ranges, potentially splitting an element or shifting entries left. Each successful mutation resets current scatterlist state and recomputes `data`/`data_end`.

FIB helpers derive the network namespace from the skb device or XDP rx queue, validate flags and `bpf_fib_lookup` size, dispatch by address family, perform direct table lookup or full route lookup, optionally check MTU, reject unsupported LWT, optionally resolve neighbours, and fill output device/MAC/MTU fields.

Helper prototype dispatch starts from program-type-specific allowlists and falls back to shared base helpers. Some helpers are gated by attach type, Kconfig options, GPL-only status, or weak external prototypes from other BPF subsystems such as storage, sockmap, and sk_msg redirect.

Verifier context access flow first validates offsets/sizes and write permissions in type-specific `*_is_valid_access()` functions, setting `info->reg_type` for special pointer fields. Conversion then lowers context field accesses to real kernel structure loads/stores. This chunk reaches `bpf_convert_ctx_access()` and covers the conversion beginning through `__sk_buff.pkt_type`; the rest is in a later chunk.

## State And Data

- `struct sk_filter` state is reference-counted and RCU-freed; attached filters are charged to `sk->sk_omem_alloc` according to `bpf_prog_size()`.
- `struct bpf_prog` carries classic `orig_prog` when needed for `sk_get_filter()` and classic reuseport freeing; socket-filter eBPF programs use `bpf_prog_put()`, while migrated classic programs are manually freed.
- skb helpers mutate `sk_buff` fields including `data`, headers, `protocol`, `mark`, `priority`, `hash`, VLAN metadata, GSO flags, checksum state, timestamps, tunnel metadata dst, secpath-derived XFRM state, and `skb->sk`.
- XDP helpers mutate `xdp_buff` `data`, `data_meta`, `data_end`, fragment metadata, XSK zero-copy fragment state, and per-CPU redirect info.
- Redirect state lives in `struct bpf_redirect_info` from `bpf_net_ctx_get_ri()`; map flush lists are retrieved with `bpf_net_ctx_get_all_used_flush_lists()`.
- `md_dst` is a lazily allocated per-CPU `metadata_dst` used by tunnel set helpers. `xfrm_bpf_md_dst` is exported under XFRM/BTF config combinations.
- `bpf_master_redirect_enabled_key` is a static key exported for master-device XDP redirect.
- `nf_conn_btf_access_lock` and `nfct_btf_struct_access` provide exported, mutex-protected indirection for conntrack BTF struct access from TC/XDP verifier paths.
- `sk_msg` helpers update `msg->sg` ring indices, sizes, copy bits, page refs, `apply_bytes`, `cork_bytes`, `data`, and `data_end`.
- Sock option helpers mutate socket options and TCP state including BPF callback flags, congestion control, RTO/delack bounds, snd cwnd clamp, TCP saved SYN data exposure, and `sk_bypass_prot_mem`.
- Segment Routing helpers rely on per-CPU `seg6_bpf_srh_states` and its `bh_lock`, `srh`, `hdrlen`, and `valid` fields.

## Dependencies

This chunk depends heavily on kernel networking and BPF infrastructure:

- BPF core/verifier/JIT APIs from `linux/filter.h`, `linux/bpf.h`, `linux/bpf_verifier.h`, BTF IDs, helper prototype types, BPF instruction emit macros, map redirect ops, storage/sockmap weak prototypes, and base/cgroup helper dispatch.
- skb, netdevice, routing, neighbour, tunnel, LWT, XDP, AF_XDP, TLS, MPTCP, cgroup, seccomp, XFRM, Segment Routing, TCP/UDP, IPv4/IPv6, flow dissector, and net namespace APIs.
- Kconfig-gated paths: `CONFIG_INET`, `CONFIG_IPV6`, `CONFIG_IPV6_SEG6_BPF`, `CONFIG_LWTUNNEL_BPF`, `CONFIG_XFRM`, `CONFIG_SYN_COOKIES`, `CONFIG_CGROUP_NET_CLASSID`, `CONFIG_SOCK_CGROUP_DATA`, `CONFIG_DEBUG_NET`, `CONFIG_BPF_SYSCALL`, BTF module config combinations.
- External helper implementations/prototypes are weak or defined elsewhere: BPF base helpers, cgroup common helpers, sock/sk storage, sockmap/hash update, sk/msg redirect, perf event output data, map redirect operations, conntrack BTF access, and kfunc-related pieces outside this chunk.

## Risks And Edge Cases

- cBPF conversion is offset-sensitive: expanded helper calls and multi-instruction jump rewrites require stable second/third-pass address calculation. Bad offset accounting would miscompile filters.
- Classic stack safety depends on `check_load_and_stores()` path masks; jump validation must prevent loops and out-of-range targets before mask indexing.
- Many helpers return `-EFAULT`, `-EINVAL`, `-ENOTSUPP`, or BPF-specific enum return codes after partially reading input; output buffers are often zeroed on failure to avoid leaking kernel memory.
- skb layout mutation can invalidate direct packet pointers. Missing a helper in `bpf_helper_changes_pkt_data()` or missing `bpf_compute_data_pointers()` after mutation would create verifier/runtime mismatches.
- Direct writes require uncloned/writable skb data. Prologue generation uses `bpf_skb_pull_data()` and returns `TC_ACT_SHOT` or `SK_DROP` on failure depending on program type.
- Redirect paths must clear per-CPU redirect state after consumption; stale `map_id`, flags, or map pointer could redirect later packets incorrectly.
- XDP redirect relies on NAPI/RCU assumptions rather than a top-level RCU read lock; drivers must flush. Debug code detects missing flushes only under debug configs.
- XDP fragmented-buffer tail adjust handles page-frag and XSK zero-copy cases differently; off-by-one shrink/grow or fragment release mistakes would corrupt frame accounting.
- sk_msg push/pop/pull manipulate ring indices and page references manually. Space exhaustion, partial split, and wraparound paths are high risk for leaks, double puts, or stale `data_end`.
- FIB helpers read routing and neighbour state under RCU-like datapath assumptions. They intentionally reject unsupported LWT and invalid neighbours, and return protocol-specific BPF status codes rather than errno in many cases.
- TCP sockopt and header-option helpers guard against callback recursion, invalid callback phases, unsupported congestion control behavior, and option duplication, but rely on caller context locks for some socket operations.
- Socket lookup helpers must distinguish full sockets, request sockets, RCU-free sockets, and refcounted sockets; callers must pair refcounted returns with `bpf_sk_release()`.
- Timestamp handling is subtle: whether a program accessed `tstamp_type` changes later `tstamp` read/write conversion semantics under `CONFIG_NET_XGRESS`.
- Access validators must reject padding and attach-type-incompatible fields; mistakes expose kernel internals or allow invalid writes.

## Unresolved Cross-Chunk References

- `bpf_convert_ctx_access()` continues after this chunk. The remaining `__sk_buff` field conversion cases, later context conversion functions, and final verifier/prog ops tables are outside this line range.
- `bpf_sock_convert_ctx_access()`, `tc_cls_act_convert_ctx_access()`, `xdp_convert_ctx_access()`, `sock_addr_convert_ctx_access()`, `sock_ops_convert_ctx_access()`, `sk_skb_convert_ctx_access()`, `sk_msg_convert_ctx_access()`, and verifier/prog ops definitions begin after this chunk.
- `sk_detach_filter()`, `sk_get_filter()`, reuseport program execution, sk_lookup program support, BPF dispatcher setup, socket casting helpers, dynptr/kfunc support, and late init registration are outside this chunk.
- Weak prototypes and subsystem hooks used here are implemented elsewhere: sock/sk storage, sockmap/hash update, sk_msg/sk_skb redirect, perf event output data, base helper dispatch, cgroup helper dispatch, conntrack BTF access provider, map redirect ops, XDP map flush/enqueue internals.
- Several helper semantics depend on struct layouts and macros from included headers, especially `struct __sk_buff`, `struct bpf_sock`, `struct bpf_sock_addr`, `struct bpf_sock_ops`, `struct sk_msg_md`, `struct xdp_md`, `struct bpf_fib_lookup`, `struct bpf_redirect_info`, and BPF verifier register/type definitions.


### chunk_8e08d73a414f_0002 lines 9867-12622

# Chunk Research: chunk_8e08d73a414f_0002

Source path: `sources/linux/net/core/filter.c`  
Line range: 9867-12622

## Scope and Boundary Notes

This chunk starts in the middle of `bpf_convert_ctx_access()` at the `struct __sk_buff` `pkt_type` case and continues through many BPF program-type context conversion tables, socket filter detach/readback helpers, reuseport and socket-lookup program support, BTF socket cast helpers, dynptr/kfunc helpers, and kfunc registration. It ends at `late_initcall(init_subsystem)`, which registers the tracing socket-iterator kfunc set.

Several functions and helpers used here are defined outside this chunk, including verifier access validators, helper-prototype selectors, skb byte-load primitives, timestamp conversion helpers, `bpf_convert_shinfo_access()`, filter attach paths, and the BTF socket type list macro definitions.

## APIs and Exports Covered

Public or externally linked symbols in this chunk include:

- `bpf_sock_convert_ctx_access()`: lowers `struct bpf_sock` virtual context fields to real `struct sock` / `struct sock_common` loads and selected writes.
- `sk_filter_verifier_ops`, `sk_filter_prog_ops`, `tc_cls_act_verifier_ops`, `tc_cls_act_prog_ops`, `xdp_verifier_ops`, `xdp_prog_ops`, `cg_skb_*`, `lwt_*`, `cg_sock_*`, `cg_sock_addr_*`, `sock_ops_*`, `sk_skb_*`, `sk_msg_*`, and `flow_dissector_*`: program-type verifier/prog operation tables.
- `sk_detach_filter()`: exported with `EXPORT_SYMBOL_GPL`, detaches and uncharges an attached socket filter.
- `sk_get_filter()`: copies the original classic BPF program for `SO_GET_FILTER`-style users.
- Under `CONFIG_INET`, `bpf_run_sk_reuseport()`, reuseport helper prototypes, `sk_reuseport_verifier_ops`, `sk_reuseport_prog_ops`, `sk_lookup_verifier_ops`, and `sk_lookup_prog_ops`.
- `bpf_prog_change_xdp()`: updates the XDP BPF dispatcher.
- BTF socket conversion helpers and prototypes: `bpf_skc_to_tcp6_sock`, `bpf_skc_to_tcp_sock`, `bpf_skc_to_tcp_timewait_sock`, `bpf_skc_to_tcp_request_sock`, `bpf_skc_to_udp6_sock`, `bpf_skc_to_unix_sock`, `bpf_skc_to_mptcp_sock`, and `bpf_sock_from_file`.
- Metadata and dynptr helpers: `bpf_skb_meta_pointer()`, `__bpf_skb_meta_store_bytes()`, `bpf_dynptr_from_skb()`, `bpf_dynptr_from_skb_meta()`, `bpf_dynptr_from_xdp()`, and `bpf_dynptr_from_skb_rdonly()`.
- kfuncs: `bpf_sock_addr_set_sun_path()`, `bpf_sk_assign_tcp_reqsk()`, `bpf_sock_ops_enable_tx_tstamp()`, `bpf_xdp_pull_data()`, and `bpf_sock_destroy()`.
- Init hooks: `bpf_kfunc_init()` and `init_subsystem()`, both registered with `late_initcall()`.

Static conversion functions in this chunk include `tc_cls_act_convert_ctx_access()`, `xdp_convert_ctx_access()`, `sock_addr_convert_ctx_access()`, `sock_ops_convert_ctx_access()`, `bpf_convert_data_end_access()`, `sk_skb_convert_ctx_access()`, `sk_msg_convert_ctx_access()`, `sk_reuseport_convert_ctx_access()`, and `sk_lookup_convert_ctx_access()`.

## Context Access Conversion Flow

The beginning of the chunk continues `bpf_convert_ctx_access()` for `struct __sk_buff`. It maps virtual skb context fields to concrete kernel object fields by emitting replacement BPF instructions into `insn_buf`:

- `pkt_type` loads the packed skb packet type byte, masks `PKT_TYPE_MAX`, and shifts on big-endian bitfield layouts.
- `queue_mapping` supports reads and bounded writes to `skb->queue_mapping`. Stores at or above `NO_QUEUE_MAPPING` are suppressed or guarded.
- VLAN, skb control buffer, `tc_classid`, `data`, `data_meta`, `data_end`, `tc_index`, `napi_id`, socket family/address/port fields, timestamps, GSO fields, `wire_len`, `sk`, and hardware timestamp fields are translated to loads/stores against `struct sk_buff`, `qdisc_skb_cb`, `bpf_skb_data_end`, `sock_common`, or `skb_shared_info`.
- `prog->cb_access` is set when the BPF program accesses `__sk_buff->cb[]`, telling later verifier/JIT paths that skb control-buffer state is used.
- Compile-time `BUILD_BUG_ON()` assertions protect ABI expectations for field sizes and offsets.

`bpf_sock_convert_ctx_access()` lowers `struct bpf_sock` fields. It allows writes to `bound_dev_if`, `mark`, and `priority`, and read-only loads for family, type, protocol, IPv4/IPv6 addresses, ports, state, and `rx_queue_mapping`. IPv6-disabled builds synthesize zero for IPv6 fields. Missing socket RX queue mapping support returns `-1`.

`tc_cls_act_convert_ctx_access()` specializes `__sk_buff->ifindex` by loading `skb->dev->ifindex`, then delegates all other fields back to `bpf_convert_ctx_access()`.

`xdp_convert_ctx_access()` translates `struct xdp_md` fields to `struct xdp_buff` fields: `data`, `data_meta`, `data_end`, RX device ifindex, RX queue index, and egress device ifindex through `xdp_buff->rxq` or `txq`.

`sock_addr_convert_ctx_access()` uses local macros to load or store nested fields reachable through `struct bpf_sock_addr_kern`:

- User address fields are accessed through `uaddr` as `sockaddr`, `sockaddr_in`, or `sockaddr_in6`.
- `user_port` relies on compile-time equality of IPv4 and IPv6 port offsets and narrows to the actual load/store byte width.
- Kernel socket fields are read through `sk`.
- Message source address fields treat `t_ctx` as `struct in_addr` or `struct in6_addr`.
- Stores preserve a temporary register by saving it into a temporary context field before loading the nested pointer.

`sock_ops_convert_ctx_access()` is the largest conversion routine in this chunk. It maps `struct bpf_sock_ops` fields to `struct bpf_sock_ops_kern`, `struct sock`, `struct sock_common`, `struct tcp_sock`, and optional skb state:

- `replylong[]` supports read/write through the kernel context.
- Connection identity fields load from `sk`.
- TCP state/stat fields use macros that first check `is_locked_tcp_sock`; unavailable or unlocked contexts return zero for reads.
- Writes to fields such as `sk_txhash` are gated by the same locked TCP/full socket checks and preserve scratch registers through `bpf_sock_ops_kern.temp`.
- Optional skb fields load `skb`, check for NULL, and then load skb data, len, TCP flags, or shared-info hardware timestamps.

`bpf_convert_data_end_access()` computes `skb->data + skb_headlen()` as `skb->data + skb->len - skb->data_len`, using `BPF_REG_AX` and saving a temporary register in `sk_skb_cb.temp_reg` when source and destination registers alias.

`sk_skb_convert_ctx_access()` overrides `__sk_buff->data_end` and `cb[]` handling for SK_SKB programs, using `sk_skb_cb` layout and setting `prog->cb_access`, then delegates remaining fields.

`sk_msg_convert_ctx_access()` translates `struct sk_msg_md` fields to `struct sk_msg`, `struct sk_msg_sg`, and socket fields. It asserts `struct sk_msg.sg` starts at offset zero, so `size` can be loaded from `struct sk_msg_sg` using the same base pointer.

## Program Operation Tables

The verifier/prog ops tables bind each BPF program type to its helper-prototype resolver, context access validator, context conversion routine, prologue generator, test-run hook, load-absolute generator, or BTF struct access hook. Most tables combine validators and helpers defined earlier in the file with conversion routines defined in this chunk.

Examples:

- Socket filters use `sk_filter_func_proto`, `sk_filter_is_valid_access`, `bpf_convert_ctx_access`, `bpf_gen_ld_abs`, and `bpf_prog_test_run_skb`.
- TC cls/act programs use TC-specific validator/prologue/BTF access and `bpf_prog_test_run_skb`.
- XDP programs use XDP-specific helpers/access/conversion, a noop prologue, XDP BTF access, and `bpf_prog_test_run_xdp`.
- CGROUP_SOCK, CGROUP_SOCK_ADDR, SOCK_OPS, SK_SKB, SK_MSG, FLOW_DISSECTOR, and LWT variants each connect their program type to the relevant conversion and helper policy.

These tables are the primary integration surface between BPF program type registration and verifier/JIT context rewriting.

## Socket Filter Detach and Readback

`sk_detach_filter()` requires that `SOCK_FILTER_LOCKED` is not set, dereferences `sk->sk_filter` under the socket lock, clears the RCU pointer, uncharges the filter with `sk_filter_uncharge()`, and returns `0` or `-ENOENT`.

`sk_get_filter()` locks the socket option path, retrieves the attached filter, and copies only the original classic BPF program (`filter->prog->orig_prog`) back to userspace. It returns:

- `0` when no filter is attached.
- `-EACCES` when the attached eBPF program has no original classic program.
- the filter instruction count when `len == 0`.
- `-EINVAL` when the supplied length is too small.
- `-EFAULT` on failed copy.

The API returns the number of filter blocks rather than bytes.

## Reuseport Program Support

Under `CONFIG_INET`, `bpf_init_reuseport_kern()` constructs `struct sk_reuseport_kern` from reuseport group state, skb, selected socket candidate, migrating socket, packet data end, hash, reuseport id, and `bind_inany`.

`bpf_run_sk_reuseport()` runs a reuseport BPF program against that kernel context and returns `reuse_kern.selected_sk` on `SK_PASS`; otherwise it returns `ERR_PTR(-ECONNREFUSED)`.

The `sk_select_reuseport` helper:

- Looks up a socket in a reuseport sockarray or other map.
- Validates that the candidate still has reuseport state.
- Rejects sockets from a different reuseport group, protocol, family, or bound address class with targeted errors.
- Stores the selected socket in `reuse_kern->selected_sk`.
- Drops refcounted sockets on error, because lookups from generic socket maps may return referenced TCP established sockets.

Reuseport program helper dispatch allows `sk_select_reuseport`, skb byte loading, relative byte loading, socket cookies, coarse time, and base helpers.

`sk_reuseport_is_valid_access()` permits read-only access to packet pointers, hash, `sk`, `migrating_sk`, and narrowable fields such as Ethernet protocol, IP protocol, `bind_inany`, and length. It annotates packet and socket pointer register types for the verifier. `sk_reuseport_convert_ctx_access()` then lowers those fields to loads from `sk_reuseport_kern`, nested `skb`, or nested `sk`.

## Socket Lookup Program Support

`bpf_sk_lookup_enabled` is a static key exported to other networking code. `bpf_sk_lookup_assign()` is the main socket-lookup selection helper:

- Validates flags (`REPLACE`, `NO_REUSEPORT`).
- Rejects refcounted sockets, non-listening TCP sockets, and UDP sockets not in `TCP_CLOSE`.
- Checks protocol and family compatibility with the lookup context.
- Rejects replacing an existing selected socket unless `BPF_SK_LOOKUP_F_REPLACE` is present.
- Stores `ctx->selected_sk` and `ctx->no_reuseport`.

`sk_lookup_func_proto()` exposes perf event output, `sk_assign`, `sk_release`, and common socket helpers via `bpf_sk_base_func_proto()`.

`sk_lookup_is_valid_access()` is read-only and supports the selected socket pointer, family/protocol, IPv4/IPv6 addresses, ports, and ingress ifindex. It preserves backward compatibility by allowing 4-byte reads of the 2-byte remote port and reads of zero padding after `remote_port`.

`sk_lookup_convert_ctx_access()` maps public `struct bpf_sk_lookup` fields into `struct bpf_sk_lookup_kern`. IPv6 source/destination pointers may be NULL, so generated code loads the pointer, skips the actual word load if NULL, and otherwise reads the selected IPv6 word. The second half of the compatibility remote-port access returns a synthetic zero halfword.

## BTF Socket Cast Helpers

The BTF ID list `btf_sock_ids` supplies type IDs for socket-family casts. The helpers convert `struct sock` / `sock_common` pointers to more specific BTF-typed socket pointers when runtime protocol, family, type, state, or protocol implementation matches:

- TCP IPv6 full socket: requires fullsock, TCP, stream, AF_INET6.
- TCP full socket: requires fullsock and `sk_is_tcp()`.
- TCP timewait and request sockets: match `tcp_prot` or `tcpv6_prot` plus state.
- UDP IPv6 full socket: requires UDP datagram AF_INET6.
- UNIX socket: uses `sk_is_unix()`.
- MPTCP socket: returns `bpf_mptcp_sock_from_subflow(sk)`.
- `bpf_sock_from_file()` maps `struct file *` to `struct socket *` through `sock_from_file()`.

`bpf_sk_base_func_proto()` exposes these helpers, plus coarse time, to socket-related program types. Most socket cast helpers are hidden unless `bpf_token_capable(prog->aux->token, CAP_PERFMON)` succeeds. The MPTCP helper uses `ARG_PTR_TO_SOCK_COMMON`, whereas most casts take `ARG_PTR_TO_BTF_ID_SOCK_COMMON`.

## Dynptr, Metadata, and kfunc Helpers

`bpf_skb_meta_pointer()` computes a pointer into skb metadata as `skb_metadata_end(skb) - skb_metadata_len(skb) + offset`.

`__bpf_skb_meta_store_bytes()` rejects nonzero flags, ensures skb writability with `bpf_try_make_writable(skb, 0)`, and copies into metadata with `memmove()`.

`bpf_dynptr_from_skb()`, `bpf_dynptr_from_skb_meta()`, and `bpf_dynptr_from_xdp()` initialize dynptrs for skb packet data, skb metadata, and XDP buffers respectively. All reject nonzero flags, set the dynptr null on invalid flags, and otherwise call `bpf_dynptr_init()` with the correct dynptr type and length. `bpf_dynptr_from_skb_rdonly()` wraps the skb dynptr initializer and marks the dynptr read-only.

`bpf_sock_addr_set_sun_path()` allows a CGROUP_SOCK_ADDR kfunc to replace a UNIX socket path. It requires AF_UNIX, rejects unnamed or too-large paths, copies `sun_path`, and updates `uaddrlen`.

`bpf_sk_assign_tcp_reqsk()` creates and attaches a synthetic TCP request socket from BPF-provided request attributes for SYN-cookie handling. When `CONFIG_SYN_COOKIES` is enabled it validates:

- attribute size and reserved fields,
- TC ingress context,
- network namespace match,
- IPv4/IPv6 packet protocol and minimum MSS,
- listening TCP non-MPTCP socket,
- sysctl support and bounds for window scaling, SACK, and timestamps.

It allocates a request sock, populates request, inet request, and TCP request fields, orphans the skb, assigns `skb->sk` to the request socket, and sets `sock_pfree` destructor. Without SYN cookies it returns `-EOPNOTSUPP`.

`bpf_sock_ops_enable_tx_tstamp()` only works during `BPF_SOCK_OPS_TSTAMP_SENDMSG_CB`, rejects flags, and marks the skb shared-info/TCP control block for BPF TX timestamp acknowledgment tracking.

`bpf_xdp_pull_data()` makes at least `len` bytes directly accessible in the linear XDP data area for non-linear XDP buffers. It returns early if the current linear data is sufficient, rejects invalid lengths or insufficient combined headroom/tailroom, may shift metadata/data downward, copies bytes from fragments into the linear area, shrinks consumed fragments, compacts the fragment array, and clears XDP fragment flags once all fragments are consumed.

`bpf_sock_destroy()` is registered for tracing socket iteration contexts. It requires a protocol destroy handler and TCP/UDP protocol, then calls `sk->sk_prot->diag_destroy(sk, ECONNABORTED)`.

## Registration Flow

`bpf_kfunc_init()` registers BTF kfunc sets for multiple BPF program types:

- skb dynptr kfuncs for SCHED_CLS, SCHED_ACT, SK_SKB, SOCKET_FILTER, CGROUP_SKB, LWT variants, NETFILTER, and TRACING.
- skb metadata dynptr kfuncs for SCHED_CLS and SCHED_ACT.
- XDP dynptr and pull-data kfuncs for XDP.
- UNIX path-setting kfunc for CGROUP_SOCK_ADDR.
- TCP request-socket assignment kfunc for SCHED_CLS.
- sock_ops TX timestamp kfunc for SOCK_OPS.

The function chains registrations with `ret = ret ?: ...`, stopping at the first failure. It is invoked with `late_initcall()`.

`init_subsystem()` registers the socket destroy kfunc set for tracing programs. `tracing_iter_filter()` restricts `bpf_sock_destroy()` to programs whose expected attach type is `BPF_TRACE_ITER`; other tracing programs receive `-EACCES`.

## State and Side Effects

State mutated in this chunk includes:

- Generated BPF instruction streams in `insn_buf`.
- `*target_size`, which communicates concrete field width after context lowering.
- `prog->cb_access` when BPF code touches skb control buffers.
- Socket filter state: `sk->sk_filter` is cleared by `sk_detach_filter()`.
- Reuseport selection state: `reuse_kern->selected_sk`.
- Socket lookup selection state: `ctx->selected_sk` and `ctx->no_reuseport`.
- skb metadata contents via `__bpf_skb_meta_store_bytes()`.
- dynptr kernel state through `bpf_dynptr_init()`, `bpf_dynptr_set_null()`, and `bpf_dynptr_set_rdonly()`.
- socket address storage and length for AF_UNIX sock_addr contexts.
- skb ownership and destructor fields in `bpf_sk_assign_tcp_reqsk()`.
- skb shared-info and TCP skb control block timestamp flags in `bpf_sock_ops_enable_tx_tstamp()`.
- XDP buffer data pointers, metadata pointers, fragment counts, fragment sizes, and fragment flags in `bpf_xdp_pull_data()`.
- BPF dispatcher state in `bpf_prog_change_xdp()`.
- Global kfunc registration tables during late init.

## Dependencies

This chunk depends heavily on:

- BPF verifier/JIT infrastructure: `struct bpf_insn`, `BPF_LDX_MEM`, `BPF_EMIT_STORE`, `BPF_RAW_INSN`, verifier ops, prog ops, register types, function prototypes, BTF kfunc registration, and dispatchers.
- Networking core structures: `sk_buff`, `skb_shared_info`, `skb_shared_hwtstamps`, `net_device`, `sock`, `sock_common`, `tcp_sock`, `tcp_skb_cb`, `sk_msg`, `xdp_buff`, `xdp_rxq_info`, `xdp_txq_info`, `sock_reuseport`, and `request_sock` variants.
- Kernel config gates: `CONFIG_NET_SCHED`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_IPV6`, `CONFIG_INET`, and `CONFIG_SYN_COOKIES`.
- Socket protocol globals and helpers such as `tcp_prot`, `tcpv6_prot`, `sk_is_tcp()`, `sk_is_udp()`, `sk_fullsock()`, `sk_is_refcounted()`, `ipv6_only_sock()`, `sock_from_file()`, `bpf_mptcp_sock_from_subflow()`, and protocol `diag_destroy`.
- skb/XDP data helpers such as `skb_headlen()`, `skb_metadata_len()`, `skb_metadata_end()`, `bpf_try_make_writable()`, `xdp_get_buff_len()`, `xdp_get_shared_info_from_buff()`, `xdp_data_hard_end()`, `xdp_data_meta_unsupported()`, `bpf_xdp_shrink_data()`, and XDP fragment flag helpers.
- TCP/SYN-cookie helpers and state: `inet_reqsk_alloc()`, `inet_rsk()`, `tcp_rsk()`, TCP sysctls, TCP timestamp clock conversion, and request socket ops.

## Risks and Edge Cases

- Context conversion correctness depends on precise field sizes and offsets; many cases are protected by `BUILD_BUG_ON()`, but unguarded nested offset assumptions still require corresponding verifier access checks outside this chunk.
- Several conversion routines use scratch registers (`BPF_REG_9`, decremented alternatives, and `BPF_REG_AX`) and temporary context fields. Register aliasing is handled locally, but mistakes can corrupt program-visible register values.
- The chunk begins mid-`bpf_convert_ctx_access()`, so validation rules for these `__sk_buff` fields are not visible here. Safety relies on earlier `*_is_valid_access()` logic.
- For socket-derived context fields, emitted instructions often dereference `skb->sk`, `bpf_sock_ops_kern.sk`, or nested socket state without local NULL checks. The program-type context creation and verifier policy must guarantee validity.
- Reuseport selection must handle map lookups from different map types. The error path drops refcounted sockets, but non-refcounted RCU sockets are left alone; this depends on map lookup lifetime semantics outside this chunk.
- `bpf_sk_lookup_assign()` rejects refcounted sockets and non-listening TCP sockets. Any mismatch between helper type annotations and runtime socket lifetime can produce unsafe selected socket references.
- `bpf_skc_to_*` helpers expose typed BTF pointers only after runtime checks. Their availability is also capability-gated; callers must handle NULL helper prototypes when lacking `CAP_PERFMON`.
- `bpf_sk_assign_tcp_reqsk()` mutates skb ownership and installs a request socket. The function has many protocol, namespace, and sysctl preconditions; missing validation would risk malformed half-open TCP state.
- `bpf_xdp_pull_data()` shifts metadata and packet pointers and consumes fragments. Any direct packet pointers checked before this kfunc become invalid, which the verifier must model through kfunc side-effect metadata not shown in this chunk.
- `bpf_sock_destroy()` calls protocol destroy handlers synchronously and assumes the BPF context has acquired socket locks. The chunk enforces attach type but not the actual lock acquisition mechanism; that contract is external.
- `bpf_kfunc_init()` uses first-error-wins registration. A failure registering one set prevents later sets from registering and can disable kfuncs for unrelated program types.

## Unresolved Cross-Chunk References

- The start of `bpf_convert_ctx_access()` and its preceding cases are outside this chunk; the local report only covers the tail of its `switch`.
- Access validators such as `sk_filter_is_valid_access`, `tc_cls_act_is_valid_access`, `xdp_is_valid_access`, `sock_filter_is_valid_access`, `sock_addr_is_valid_access`, `sock_ops_is_valid_access`, `sk_skb_is_valid_access`, `sk_msg_is_valid_access`, `flow_dissector_is_valid_access`, and `lwt_is_valid_access` are referenced but not defined here.
- Helper prototype selectors such as `sk_filter_func_proto`, `tc_cls_act_func_proto`, `xdp_func_proto`, `cg_skb_func_proto`, `sock_filter_func_proto`, `sock_addr_func_proto`, `sock_ops_func_proto`, `sk_skb_func_proto`, `sk_msg_func_proto`, and `flow_dissector_func_proto` are referenced but mostly defined earlier.
- Low-level byte-load helpers (`____bpf_skb_load_bytes`, `____bpf_skb_load_bytes_relative`) and generic helpers (`bpf_base_func_proto`, `bpf_sk_release_proto`, `bpf_event_output_data_proto`) are external to this chunk.
- Timestamp and shared-info conversion helpers (`bpf_convert_tstamp_write`, `bpf_convert_tstamp_read`, `bpf_convert_tstamp_type_read`, `bpf_convert_shinfo_access`) are used but defined elsewhere.
- Filter attach/charge paths are outside this chunk; this chunk only covers detach and readback.
- BTF socket type macro expansion (`BTF_SOCK_TYPE_xxx`) and enum/index mapping are not visible here but are required for the `btf_sock_ids` layout.
- Verifier metadata for kfunc side effects, especially pointer invalidation after `bpf_xdp_pull_data()` and locking requirements for `bpf_sock_destroy()`, is not shown here.

