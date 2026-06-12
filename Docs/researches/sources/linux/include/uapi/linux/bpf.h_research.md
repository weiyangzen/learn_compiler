# Research: sources/linux/include/uapi/linux/bpf.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e52eb42c0e54_0001: lines 1-6944
- chunk_fc6eb2dcd162_0002: lines 6945-7705

## Synthesized Findings

### chunk_e52eb42c0e54_0001 lines 1-6944

# Chunk Research: chunk_e52eb42c0e54_0001

Source path: `sources/linux/include/uapi/linux/bpf.h`
Line range: 1-6944

## Scope

This chunk covers the first 6,944 lines of the Linux UAPI BPF header. It defines public constants, instruction encoding pieces, syscall command IDs, map/program/attach/link type enums, `union bpf_attr`, the generated BPF helper ID surface, helper flag constants, and the beginning of user-visible BPF context/data structures. The chunk ends inside `struct bpf_sock_ops`, so that structure and later socket operation constants are incomplete here.

## APIs And ABI Surface

- Header guard and dependencies: `_UAPI__LINUX_BPF_H__` wraps the file, with type dependencies from `<linux/types.h>` and classic BPF opcode dependencies from `<linux/bpf_common.h>`.
- Instruction encoding API: lines 14-80 add extended eBPF opcode classes and fields (`BPF_JMP32`, `BPF_ALU64`, `BPF_DW`, `BPF_MEMSX`, `BPF_ATOMIC`, endian conversion, signed/unsigned jump encodings, `BPF_CALL`, `BPF_EXIT`), atomic operation immediates (`BPF_FETCH`, `BPF_XCHG`, `BPF_CMPXCHG`, acquire/release markers), register IDs `BPF_REG_0` through `BPF_REG_10`, and `struct bpf_insn`.
- Map key and iterator ABI: `struct bpf_lpm_trie_key`, `struct bpf_lpm_trie_key_hdr`, `struct bpf_lpm_trie_key_u8`, `struct bpf_cgroup_storage_key`, `enum bpf_cgroup_iter_order`, and `union bpf_iter_link_info` expose LPM trie keys, cgroup-storage keys, and iterator link creation parameters.
- BPF syscall command API: lines 156-955 document commands such as map create/update/delete/batch operations, program load/test/query, object pin/get, attach/detach, BTF load/get, link create/update/detach, iterator creation, token creation, stream read, and struct_ops association. `enum bpf_cmd` then assigns stable command numbers through `__MAX_BPF_CMD`.
- Type enums: the chunk exports `enum bpf_map_type`, `enum bpf_prog_type`, `enum bpf_attach_type`, `enum bpf_link_type`, and `enum bpf_perf_event_type`. These enum values are ABI-relevant because user space and kernel dispatch tables interpret their numeric values.
- Attach/load/map flags: cgroup attach flags (`BPF_F_ALLOW_OVERRIDE`, `BPF_F_ALLOW_MULTI`, `BPF_F_REPLACE`, ordering and ID flags), `BPF_PROG_LOAD` flags (`BPF_F_STRICT_ALIGNMENT`, `BPF_F_ANY_ALIGNMENT`, test flags, sleepable, XDP-frags, device-bound, token FD), map creation flags (`BPF_F_NO_PREALLOC`, `BPF_F_MMAPABLE`, `BPF_F_INNER_MAP`, arena/ringbuf/token/hash-related flags), query/test-run flags, and kprobe/uprobe/netfilter link flags.
- Pseudo instruction constants: `BPF_PSEUDO_MAP_FD`, `BPF_PSEUDO_MAP_IDX`, `BPF_PSEUDO_MAP_VALUE`, `BPF_PSEUDO_MAP_IDX_VALUE`, `BPF_PSEUDO_BTF_ID`, `BPF_PSEUDO_FUNC`, `BPF_PSEUDO_CALL`, and `BPF_PSEUDO_KFUNC_CALL` define verifier/JIT interpretation of `ldimm64` and call instruction fields.
- `union bpf_attr`: line 1510 starts the central syscall argument ABI. It contains command-specific layouts for map creation, element operations, batch operations, program load, object pin/get, program attach/detach, test run, ID iteration/get-by-ID, info lookup, query, raw tracepoint open, BTF load, task FD query, link create/update/detach, stats, iterator creation, map binding, token creation, program stream read, and struct_ops association. The union is explicitly `aligned(8)`.
- Helper documentation and helper IDs: lines 1927-5903 contain parsable RST-style helper documentation consumed by `scripts/bpf_doc.py`. Lines 5904-6136 define `___BPF_FUNC_MAPPER`, compatibility macro `__BPF_FUNC_MAPPER`, and `enum bpf_func_id`. The mapper currently names 212 helper entries from `unspec` value 0 through `cgrp_storage_delete` value 211 and notes that the helper list is effectively frozen in favor of kfuncs.
- Helper flags: lines 6138-6313 define flags and mode enums used by helpers for checksum updates, tunnel keys, stack collection, perf/ringbuf output, csum levels, skb room adjustment, local storage creation, branch records, ringbuf query bits, `sk_assign`, `bpf_bprm_opts_set`, and redirect behavior.
- Metadata pointer ABI: `__bpf_md_ptr(type, name)` wraps verifier-visible metadata pointers in an 8-byte aligned union with a 64-bit anonymous bitfield, preserving 64-bit slot layout even when user-space compilation uses different pointer widths.
- Program context and return-code structs/enums in this chunk: `struct __sk_buff`, `struct bpf_tunnel_key`, `struct bpf_xfrm_state`, `enum bpf_ret_code`, `struct bpf_sock`, `struct bpf_tcp_sock`, `struct bpf_sock_tuple`, `enum tcx_action_base`, `struct bpf_xdp_sock`, `enum xdp_action`, `struct xdp_md`, `struct bpf_devmap_val`, `struct bpf_cpumap_val`, `enum sk_action`, `struct sk_msg_md`, `struct sk_reuseport_md`, `struct bpf_prog_info`, `struct bpf_map_info`, `struct bpf_btf_info`, `struct bpf_link_info`, `struct bpf_token_info`, `struct bpf_sock_addr`, and the first part of `struct bpf_sock_ops`.

## Control Flow And Data Flow

- This is a declarative UAPI header, so there is no executable control flow. Its control behavior is indirect: numeric constants and tagged union layouts drive kernel-side dispatch in the `bpf()` syscall, verifier behavior, JIT code generation, attach/link management, and user-space introspection.
- Syscall flow is encoded as `enum bpf_cmd` plus matching `union bpf_attr` members. User space sets `cmd`, fills the corresponding `bpf_attr` variant, and the kernel interprets only the fields valid for that command. Some variants intentionally share storage through anonymous unions, such as `target_fd`/`target_ifindex`, `attach_prog_fd`/`attach_btf_obj_fd`, and `relative_fd`/`relative_id`.
- Link-creation flow is particularly multiplexed. `bpf_attr.link_create` contains common `prog_fd`/`map_fd`, target, attach type, and flags, followed by an attach-type-specific union for BTF targets, iterators, perf-event cookies, kprobe/uprobe multi arrays, tracing cookies, netfilter hook data, tcx/netkit/cgroup relative ordering, and related revision checks.
- Helper-call flow is encoded through `BPF_CALL` instruction immediates. `___BPF_FUNC_MAPPER` is the single source in this chunk that maps helper names to stable integer IDs, and `enum bpf_func_id` is generated from it.
- Documentation flow is source-to-manpage: the helper comment block is formatted for `scripts/bpf_doc.py`, then `rst2man`. The comment explicitly preserves some trailing whitespace for RST paragraph behavior, so formatting-only edits can change generated documentation.
- Program-context flow is verifier-mediated. Structs such as `__sk_buff`, `xdp_md`, `sk_msg_md`, `sk_reuseport_md`, `bpf_sock_addr`, and `bpf_sock_ops` expose read/write fields according to program type and attach type. Comments in the structs record byte order and access restrictions that verifier and kernel context-conversion code must honor.

## State And Invariants

- ABI stability is the primary invariant. Enum numeric order, struct field order, field sizes, alignment attributes, and anonymous union overlays are externally visible to user space.
- Several structs state that new fields can only be appended: `__sk_buff`, `bpf_xfrm_state`, `xdp_md`, `bpf_devmap_val`, `bpf_cpumap_val`, `sk_msg_md`, and `bpf_sock_ops` comments all encode append-only expectations. Changing existing fields would break CO-RE, libbpf, loaders, and compiled BPF programs.
- `union bpf_attr` is versioned by size passed to the syscall; adding fields at the end of existing command structs or into reserved/padded locations is less risky than reordering. The `aligned(8)` attribute and `__aligned_u64` pointers are part of 32-bit/64-bit user-space compatibility.
- Helper IDs are stable. The chunk explicitly warns that the helper list is effectively frozen; new functionality should generally use kfuncs, which have weaker stability guarantees.
- Many flags share bit positions in command-specific namespaces. For example `BPF_F_REPLACE` and map `BPF_F_LINK` are not globally interchangeable despite using the same prefix pattern. Consumers must interpret flags in the context of the command/helper field that carries them.
- Network byte order is repeatedly part of the ABI for socket and packet metadata fields (`remote_ip4`, `remote_ip6`, `remote_port`, `tunnel_flags`, `dst_port`, etc.), while some local fields are host order (`local_port`, `src_port`). Misinterpreting byte order changes program behavior without compiler errors.

## Dependencies

- Type dependencies come from Linux UAPI scalar and endian types such as `__u8`, `__u16`, `__u32`, `__u64`, `__s16`, `__s32`, `__be16`, `__be32`, and `__aligned_u64`.
- Classic BPF constants in `<linux/bpf_common.h>` provide baseline instruction encoding pieces extended by this header.
- Kernel implementation dependencies are not included here but are implied by enum and struct comments: syscall dispatch for `bpf_cmd`, verifier handling for instruction encodings and pseudo sources, BPF map implementations, program-type attach logic, BTF, bpf_link, perf events, cgroups, netfilter, XDP, TC/TCX, netkit, sockmap, ringbuf/user-ringbuf, local storage, arena, and struct_ops.
- Tooling dependencies include `scripts/bpf_doc.py` and `rst2man` for helper manual generation, `bpf_types.h` for keeping `bpf_link_type_strs[]` synchronized with `enum bpf_link_type`, and userspace libraries such as libbpf that consume the UAPI.
- Some comments reference external kernel documentation or sample helpers, including `Documentation/bpf/kfuncs.rst` and endian helpers in `samples/bpf/bpf_endian.h`.

## Risks

- ABI break risk is high for any edit that renumbers enums, changes struct layout, removes anonymous padding, changes `__aligned_u64` usage, or moves fields inside `union bpf_attr`.
- Parser/generator risk exists in helper documentation. The large helper comment block has RST-sensitive formatting and intentional trailing whitespace; automated cleanup tools can break generated manpages.
- Macro expansion risk exists around `___BPF_FUNC_MAPPER`. The mapper is variadic and supports old callers through `__BPF_FUNC_MAPPER`; changing its signature or line-continuation backslashes can break in-tree and out-of-tree users.
- Semantic flag collisions are easy because many flags have identical names or bit positions but different command/helper namespaces. Documentation or binding generators need to preserve namespace context.
- Partial-struct risk at this chunk boundary: `struct bpf_sock_ops` is open at line 6944 and continues in the next chunk. Any analysis of its full ABI, append-only boundary, callback flags, or operation codes must include later lines.
- Endianness and access-width comments are part of the usable contract for BPF context fields. Bindings that flatten these structs without carrying byte-order/access semantics can produce subtly wrong BPF programs.
- Tracing program stability is explicitly weaker than other UAPI surfaces because tracing program contexts can depend on kernel internals. This chunk documents that tracing program types are not stable across kernel releases.

## Unresolved Cross-Chunk References

- `struct bpf_sock_ops` continues after line 6944. Later fields, callback flags, sock_ops operation enums, TCP state enums, FIB lookup structs, CO-RE relocation structs, iterator state, kfunc flags, and final header closure are outside this chunk.
- The chunk references callback flags in `uapi/linux/tcp.h`, but the actual flag definitions are not visible here.
- `bpf_link_type_strs[]` synchronization in `bpf_types.h` is referenced but not present in this chunk.
- Kernel-side implementations for all commands, helpers, verifier logic, attach logic, and map/program/link object lifetimes are outside this UAPI header.
- Full validation of helper documentation completeness requires comparing the comment block against `___BPF_FUNC_MAPPER` and kernel helper implementations; only the local mapper/documentation relationship is visible in this chunk.


### chunk_fc6eb2dcd162_0002 lines 6945-7705

# Chunk Research: chunk_fc6eb2dcd162_0002

Source: `sources/linux/include/uapi/linux/bpf.h`, lines 6945-7705.

## Scope

This chunk covers the tail of the UAPI BPF header. It begins inside the user-visible socket-operations context definition, continues through callback flags, socket-operation opcodes, TCP-state constants, helper option constants, packet-routing and flow-dissector contexts, BTF/CO-RE relocation metadata, opaque BPF object handles, timer/kfunc flags, and ends at the file header guard. The content is ABI surface rather than executable implementation: the "control flow" is expressed through callback operation values, flags passed to helpers, and input/output fields shared between BPF programs, libbpf, LLVM/Clang, the verifier, and kernel subsystems.

## APIs and ABI Surface

- The visible tail of the socket-ops context exports packet-inspection fields for TCP header-option callbacks: `skb_data`, `skb_data_end`, `skb_len`, `skb_tcp_flags`, and `skb_hwtstamp`. These fields are available under specific `BPF_SOCK_OPS_*` callbacks and are typed through `__bpf_md_ptr` where verifier-aware metadata pointers are required.
- `bpf_sock_ops_cb_flags` defines opt-in callback bits for socket operations: RTO, retransmit, TCP state changes, RTT samples, all-header-option parsing, unknown-header-option parsing, and BPF-written header options. `BPF_SOCK_OPS_ALL_CB_FLAGS` is the current mask of supported bits.
- The `SK_BPF_CB_*` enum exposes per-socket callback feature flags, currently `SK_BPF_CB_TX_TIMESTAMPING`, with `SK_BPF_CB_MASK` covering the supported socket callback flag set.
- The socket-ops operation enum exports callback opcode values for `BPF_PROG_TYPE_SOCK_OPS`. It includes connection setup callbacks, congestion/RTT hooks, retransmission/RTO notifications, TCP header-option parsing/writing callbacks, and TX timestamping callbacks. The comment says new entries can only be appended.
- The BPF TCP-state enum mirrors kernel TCP states (`BPF_TCP_ESTABLISHED` through `BPF_TCP_BOUND_INACTIVE`, plus `BPF_TCP_MAX_STATES`) and is checked against the kernel TCP-state list elsewhere.
- The `TCP_BPF_*` and `SK_BPF_*` constants define BPF-specific `getsockopt`/`setsockopt` option names for socket operations: initial congestion window, send congestion-window clamp, delayed ACK/RTO values, SYN packet retrieval forms, sock-ops callback flags, socket callback flags, and protected-memory bypass.
- `BPF_LOAD_HDR_OPT_TCP_SYN` flags `bpf_load_hdr_opt()` behavior for TCP SYN option loading.
- `BPF_WRITE_HDR_TCP_CURRENT_MSS` and `BPF_WRITE_HDR_TCP_SYNACK_COOKIE` describe special `args[0]` modes for `BPF_SOCK_OPS_HDR_OPT_LEN_CB` and `BPF_SOCK_OPS_WRITE_HDR_OPT_CB`.
- `struct bpf_perf_event_value` is a helper result payload for perf counters, carrying `counter`, `enabled`, and `running` values.
- Device cgroup access and device-type enums (`BPF_DEVCG_ACC_*`, `BPF_DEVCG_DEV_*`) plus `struct bpf_cgroup_dev_ctx` define the context passed to cgroup device BPF programs.
- `struct bpf_raw_tracepoint_args` exposes a flexible raw tracepoint argument array as `__u64 args[0]`.
- `BPF_FIB_LOOKUP_*` flags, `BPF_FIB_LKUP_RET_*` return codes, and `struct bpf_fib_lookup` define the contract for `bpf_fib_lookup()`: caller-supplied address, protocol, length, interface, routing table, source, mark, and output nexthop/MAC/VLAN/MTU fields.
- `struct bpf_redir_neigh` defines the nexthop input for neighbor redirection when skipping full FIB lookup.
- `enum bpf_check_mtu_flags` and `enum bpf_check_mtu_ret` define the flag and return-code ABI for `bpf_check_mtu()`.
- `enum bpf_task_fd_type` describes the kind of tracing attachment represented by a task FD, including raw tracepoints, tracepoints, kernel probes/return probes, and user probes/return probes.
- Flow-dissector flags and `struct bpf_flow_keys` define the BPF flow-dissector context: header offsets, protocol identity, fragmentation/encapsulation booleans, ports, IPv4/IPv6 addresses, flags, and IPv6 flow label.
- `struct bpf_func_info`, `struct bpf_line_info`, and `BPF_LINE_INFO_*` macros define debug/metadata records that map BPF instruction offsets to BTF type IDs and source locations.
- Opaque runtime object records are exported for BPF map values and helper-managed objects: `bpf_spin_lock`, `bpf_timer`, `bpf_task_work`, `bpf_wq`, `bpf_dynptr`, `bpf_list_head`, `bpf_list_node`, `bpf_rb_root`, `bpf_rb_node`, and `bpf_refcount`. These intentionally expose only storage size and alignment.
- `struct bpf_sysctl` defines the context for sysctl programs, exposing read/write mode and file position.
- `struct bpf_sockopt` defines the socket-option hook context with the socket pointer, option buffer bounds, level, option name, option length, and return value.
- `struct bpf_pidns_info` provides PID/TGID values in a PID namespace.
- `struct bpf_sk_lookup` defines the user-visible SK_LOOKUP context with selected socket or test-run cookie, address family, protocol, remote/local IPv4 or IPv6 endpoints, local port, and ingress interface.
- `struct btf_ptr` and `BTF_F_*` flags define typed-pointer formatting inputs for `bpf_snprintf_btf()`.
- `enum bpf_core_relo_kind` and `struct bpf_core_relo` define the CO-RE relocation ABI emitted by LLVM, consumed by libbpf, and passed toward the kernel. Relocation kinds cover field offsets/sizes/existence/signedness, bitfield shifts, local/target type IDs, type existence/size/matching, and enum-value existence/value.
- `BPF_F_TIMER_ABS` and `BPF_F_TIMER_CPU_PIN` define `bpf_timer_start()` behavior.
- `struct bpf_iter_num` exports opaque state for the BPF numeric iterator.
- `enum bpf_kfunc_flags` exports kfunc behavior flags, currently `BPF_F_PAD_ZEROS`.
- `struct bpf_insn_array_value` defines the value stored in `BPF_MAP_TYPE_INSN_ARRAY` entries, with original, translated, and JITed instruction offsets.

## Control Flow and Callback Semantics

The chunk has no executable C functions, but it encodes several kernel-to-BPF control-flow contracts:

- Socket-ops callback dispatch is controlled by the operation enum and callback flag enum. Programs enable selected events through callback flags, and the kernel later invokes the program with `sock_ops->op` set to values such as `BPF_SOCK_OPS_RTO_CB`, `BPF_SOCK_OPS_RETRANS_CB`, `BPF_SOCK_OPS_STATE_CB`, `BPF_SOCK_OPS_PARSE_HDR_OPT_CB`, `BPF_SOCK_OPS_HDR_OPT_LEN_CB`, or `BPF_SOCK_OPS_WRITE_HDR_OPT_CB`.
- Header-option handling is a two-phase write flow. The kernel calls `BPF_SOCK_OPS_HDR_OPT_LEN_CB` so a program can reserve option space, then calls `BPF_SOCK_OPS_WRITE_HDR_OPT_CB` so the program can write the actual bytes. Parsing uses `BPF_SOCK_OPS_PARSE_HDR_OPT_CB`, optionally for all headers or only unknown options depending on flags.
- Syncookie and SYNACK handling add an alternate path where `args[0]` can indicate `BPF_WRITE_HDR_TCP_SYNACK_COOKIE`, and SYN retrieval may come either from the just-received SYN or from a previously saved SYN packet.
- TX timestamping uses the socket callback feature flag `SK_BPF_CB_TX_TIMESTAMPING` and a sequence of socket-ops callbacks: scheduling through the device layer, software send, hardware phase, ACK completion for a sendmsg batch, and sendmsg correlation.
- FIB lookup control flow is flag-driven. `BPF_FIB_LOOKUP_DIRECT` bypasses rules, `BPF_FIB_LOOKUP_OUTPUT` changes lookup perspective, `BPF_FIB_LOOKUP_SKIP_NEIGH` skips neighbor resolution, and table/source/mark flags request specific route-table or policy inputs. Return codes then tell the BPF program whether forwarding can continue, whether to drop, whether neighbor lookup is missing, whether fragmentation/MTU handling is needed, or whether source-address derivation failed.
- Flow dissector behavior is also flag-driven: programs can request parsing of the first fragment, stop at IPv6 flow labels, or stop at encapsulation boundaries.
- CO-RE relocation flow spans build time and load time. LLVM emits `struct bpf_core_relo` records with an instruction offset, root BTF type ID, access-string offset, and relocation kind. libbpf interprets the access string and target kernel BTF to patch BPF instructions or validate type/field/enum properties before load.
- Instruction-array map entries have a before/after load lifecycle. Before program load, only `orig_off` should name an instruction and the remaining fields should be zero. After verification/loading, the verifier rewrites `xlated_off` and `jitted_off`, with deleted translated instructions represented by `(u32)-1`.

## State and Data Layout

- This header is UAPI, so struct sizes, field order, enum values, alignment, and padding are persistent ABI. Several comments explicitly require adding fields or enum entries only at the end.
- Metadata pointer fields use `__bpf_md_ptr(...)`, which keeps user-space-visible layout compatible while representing verifier-treated pointer fields in BPF contexts.
- `struct bpf_fib_lookup` uses multiple unions for input/output overlays. For example, `tot_len` is input while `mtu_result` is output; `tos`/`flowinfo` input overlays `rt_metric` output; VLAN output overlays `tbid` input; and policy-routing `mark` input overlays source/destination MAC output. Callers must know which fields remain meaningful after helper return.
- `struct bpf_fib_lookup` carries mixed endian fields: address and port values use network order (`__be16`, `__be32`, or comments for IPv6 arrays), while indexes, flags, table IDs, and metrics are host-order integral values.
- `struct bpf_flow_keys` records parsed packet state, including network and transport header offsets, address protocol, fragmentation/encapsulation booleans, L4 protocol, L2 protocol, ports, address unions, parser flags, and flow label.
- Opaque object structs expose only reserved storage and alignment. This lets BPF C code embed these objects in maps while keeping internal kernel implementation hidden. Alignment attributes are part of the verifier and BTF layout contract.
- `struct bpf_sockopt` and `struct bpf_sk_lookup` expose mutable context state. `bpf_sockopt.retval`, `optlen`, and selected socket state can be used by BPF program logic, while `optval`/`optval_end` are bounded buffers that the verifier can reason about.
- `struct bpf_core_relo` stores `kind` as `enum bpf_core_relo_kind`, tying relocation records directly to the public enum value set. The access-string offset points into the `.BTF` string section rather than embedding strings in the record.
- `BPF_LINE_INFO_LINE_NUM()` and `BPF_LINE_INFO_LINE_COL()` encode source line and column into one `line_col` field by using the upper bits for line number and the low 10 bits for column.
- `struct bpf_insn_array_value` has an explicit trailing 32-bit bitfield hole, preserving a 16-byte value size and reserving space without exposing another named field.

## Dependencies

- The chunk depends on fixed-width Linux UAPI integer and endian typedefs such as `__u8`, `__u16`, `__u32`, `__u64`, `__s32`, `__be16`, and `__be32`.
- The context pointer fields depend on `__bpf_md_ptr`, defined earlier in the header, and on forward declarations for BPF-visible objects such as `struct bpf_sock`.
- Socket-ops constants depend on kernel TCP internals for callback scheduling, TCP state names, retransmission/RTO metadata, RTT sampling, SYN/SYNACK handling, TCP header-option helpers, and TX timestamping integration.
- Helper names referenced in comments are defined elsewhere in the BPF helper/kfunc ABI: `bpf_load_hdr_opt()`, `bpf_reserve_hdr_opt()`, `bpf_store_hdr_opt()`, `bpf_getsockopt()`, `bpf_setsockopt()`, `bpf_fib_lookup()`, `bpf_check_mtu()`, `bpf_snprintf_btf()`, and `bpf_timer_start()`.
- Network constants referenced by comments are external to this chunk: address families `AF_INET`/`AF_INET6`, protocols such as `IPPROTO_TCP`/`IPPROTO_UDP`, Ethernet protocol constants `ETH_P_*`, TCP option names such as `TCP_SAVE_SYN` and `TCP_SAVED_SYN`, interface indexes, routing table IDs, and neighbor/MAC/VLAN concepts.
- `enum bpf_task_fd_type` depends on tracing attachment concepts from tracepoints, kprobes, kretprobes, uprobes, and uretprobes.
- BTF/CO-RE metadata depends on LLVM emitting `__builtin_preserve_access_index()` relocation records, libbpf interpreting `.BTF` and `.BTF.ext` data, and the kernel/verifier exposing target BTF type information.
- Opaque object records depend on kernel verifier support for specific map-value embedded object types: spin locks, timers, task work, work queues, dynptrs, linked lists, red-black trees, and reference counters.

## Risks and Edge Cases

- Because this is UAPI, numeric enum values and struct layouts are ABI-sensitive. Reordering enum entries, inserting socket-ops opcodes before the end, changing opaque object sizes, or altering union layout would break compiled BPF programs and user-space loaders.
- The chunk begins mid-struct, so the visible `skb_*` fields must be interpreted with the earlier fields and comments from the same socket-ops context. Misreading these tail fields in isolation could miss callback-specific access restrictions.
- Socket-ops header-option fields have callback-dependent validity. `skb_data` is unavailable for `BPF_SOCK_OPS_HDR_OPT_LEN_CB`, while `skb_tcp_flags` remains available there. Programs that assume packet data exists in every header-option callback will fail verifier checks or read invalid context state.
- Callback flags are opt-in and mask-limited. User-space that sets bits outside `BPF_SOCK_OPS_ALL_CB_FLAGS` or `SK_BPF_CB_MASK` risks rejection or undefined future compatibility behavior.
- The socket-ops operation enum is append-only. Programs or tooling that assume a dense known maximum instead of checking the current header/kernel may mishandle newer callbacks.
- The TCP-state enum is intended to mirror kernel TCP state definitions, with a build check elsewhere. Any kernel-side mismatch requires conversion before invoking BPF programs; otherwise BPF programs would observe incorrect state IDs.
- `TCP_BPF_SYN*` options have context-sensitive availability. The just-received SYN is only available when writing a SYNACK; saved SYN retrieval depends on a prior `TCP_SAVE_SYN`. The documented `-ENOENT` and `-ENOSPC` paths must be handled by BPF programs.
- `struct bpf_fib_lookup` overlays input and output fields. Reading input-only fields after helper return, or failing to initialize the correct input side of a union before helper call, can produce subtle routing decisions.
- `BPF_FIB_LOOKUP_SKIP_NEIGH` and return code `BPF_FIB_LKUP_RET_NO_NEIGH` split route lookup from neighbor resolution. Programs must handle neighbor-missing cases before redirecting packets.
- MTU-related APIs distinguish ordinary fragmentation from GSO re-segmentation. Treating `BPF_MTU_CHK_RET_SEGS_TOOBIG` the same as success or ordinary fragmentation can produce invalid forwarding behavior.
- Flow keys use unions for IPv4 and IPv6 addresses and rely on `addr_proto`/`n_proto`/`ip_proto` to interpret them. Consumers must not read IPv4 fields for IPv6 packets or vice versa.
- Opaque structs reserve space but not semantics. User programs must not infer internal kernel state from `__opaque` arrays; only helpers/kfuncs should manipulate them.
- `BTF_F_PTR_RAW` allows raw pointer rendering and is documented as equivalent to `%px`. Its use has information-disclosure implications and must be controlled by helper/verifier policy outside this header.
- CO-RE relocation access strings encode field and array indices rather than source names. Loader correctness depends on interpreting those index paths against BTF exactly as LLVM emitted them.
- `BPF_LINE_INFO_LINE_COL` reserves only 10 bits for column. Very large column values are truncated by the encoding convention.
- `struct bpf_insn_array_value` offsets are rewritten by the verifier after load. User space must initialize only `orig_off` before load and must tolerate `xlated_off == (u32)-1` when an original instruction is deleted.

## Unresolved Cross-Chunk References

- The range starts inside the definition of the socket-ops context. Earlier fields, the struct name, preceding callback documentation, and the definition of `__bpf_md_ptr` are outside this chunk.
- The detailed helper declarations and documentation for socket option helpers, header-option helpers, FIB lookup, MTU checking, BTF formatting, timers, and kfuncs are elsewhere in `bpf.h` or generated helper documentation.
- Kernel implementation sites that consume these UAPI definitions are outside this chunk, including TCP socket-ops dispatch, cgroup device hook execution, raw tracepoint invocation, FIB/neighbor lookup, flow dissector integration, SK_LOOKUP attachment, BTF/CO-RE relocation handling, and verifier rewriting of instruction-array map entries.
- The build check that compares `BPF_TCP_*` values with kernel TCP states is referenced as living in `net/ipv4/tcp.c`, not visible here.
- The map type `BPF_MAP_TYPE_INSN_ARRAY` and the verifier behavior that rewrites `struct bpf_insn_array_value` are defined earlier or in kernel implementation files outside this line range.
- The final line closes `_UAPI__LINUX_BPF_H__`; all top-level declarations after this header guard are absent because this is the file tail.

