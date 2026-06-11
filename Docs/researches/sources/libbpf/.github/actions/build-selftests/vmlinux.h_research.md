# Research: sources/libbpf/.github/actions/build-selftests/vmlinux.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/libbpf/.github/actions/build-selftests/vmlinux.h`
Chunk count: 9

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00001-of-00009_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00002-of-00009_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00003-of-00009_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00004-of-00009_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00005-of-00009_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00006-of-00009_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00007-of-00009_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00008-of-00009_research.md` |
| 9 | 2097152-2270097 | `Docs/researches/chunks/sources/libbpf/.github/actions/build-selftests/vmlinux.h/chunk-a5941b1b1572-00009-of-00009_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a5941b1b1572-00001-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is the beginning of a generated Linux kernel ABI/BTF header used for building libbpf selftests. It is data-definition only: header guard, compiler attributes, helper symbol attributes, and a large set of kernel enum/typedef constants. No executable logic, functions, structs, or tests are visible in this chunk.

Important setup visible at the top:
- `__VMLINUX_H__` prevents multiple inclusion.
- Unless `BPF_NO_PRESERVE_ACCESS_INDEX` is defined, Clang applies `__attribute__((preserve_access_index))` to records. This is central to BPF CO-RE style compilation.
- `__ksym` maps declarations into `.ksyms`, and `__weak` maps to `__attribute__((weak))`.

The bulk of the chunk is ABI constants from many kernel subsystems: BPF syscall/API enums (`bpf_cmd`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_func_id`, BPF register/type verifier enums), BTF constants, XDP/netdev/netlink/rtnetlink/ethtool/tc attributes, TCP/UDP/IP/XFRM state and stats enums, block/ATA/NVMe/io_uring constants, ext4 flags, tracing/ftrace/perf enums, ACPI table/event enums, crypto/ASN.1/OID enums, compression enums for zstd/inflate, CPU hotplug/scheduler/cache enums, and many device/driver-facing constants.

Integration role: this header provides a frozen compile-time view of kernel types and constants for BPF programs/selftests. BPF code can include it to refer to kernel enum values without depending on system headers. The `preserve_access_index` pragma indicates it is intended to support relocation against BTF layouts when records appear later in the file.

Dependencies and assumptions:
- Requires a Clang-compatible compiler for `#pragma clang attribute` and BPF CO-RE attributes.
- Uses GCC/Clang attributes such as `section`, `weak`, and enum mode attributes.
- Contains kernel ABI values directly; consumers depend on these numeric values matching the target test kernel snapshot.

Risks:
- This is a large generated ABI snapshot; manual edits are high risk and should be avoided.
- Numeric constants include signed negatives, large unsigned values, and `ULL` masks; changing suffixes or types can alter compile-time behavior.
- Some generated names use suffixes like `___2` to avoid collisions, and this chunk even defines `false`/`true` as enum values, so include ordering with other headers can matter.
- The chunk is partial and ends inside `enum dcbnl_tc_attrs`; later declarations and closing pragmas are not visible here.

Study notes:
- Treat this file as generated infrastructure, not hand-authored source.
- When debugging BPF selftest build failures, first check whether the failing symbol is present in this generated header and whether its enum value matches the expected kernel/libbpf version.
- The most relevant sections for libbpf work in this chunk are the `BPF_*`, `bpf_*`, `BTF_*`, `btf_*`, `XDP_*`, `NETDEV_*`, `TCA_*`, and netlink/rtnetlink enum groups.

### Chunk 2: `chunk-a5941b1b1572-00002-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

Partial view of a generated kernel `vmlinux.h` header used by libbpf selftest builds. This chunk is dominated by BTF-derived C declarations: kernel enums, typedefs, small structs, and ABI-shaped constants rather than executable logic.

Important symbols include large families of UAPI/kernel enums for networking (`devlink_*`, `ethtool_*`, `netdev_*`, `nft_*`, `nf_*`, `xdp_*`, `xfrm_*`), storage and DMA (`dma_*`, `req_op`, `blk_*` typedefs), memory management (`pageflags`, `vm_event_item`, `zone_*`, `migrate_*`), tracing/perf (`perf_*`, `trace_*`, `ftrace_*`), io_uring (`io_uring_op`, registration/restriction enums), RDMA/IB (`ib_*`, `rdma_*`), TPM (`tpm*`, `tpm2_*`), scheduler/workqueue (`wq_*`, `worker_*`, `sched_tunable_scaling`), and x86-specific ABI/state (`x86_*`, `xfeature`, mitigation enums). It also defines primitive Linux integer aliases (`u8/u16/u32/u64`, `s32/s64`, endian-marked aliases), pointer-sized types, and selected structs used by kernel subsystems and compression code (`BIT_DStream_t`, `FSE_*`, `HUF_*`, `LZ4_streamDecode_t`, `ZSTD_*`, `list_head`, `atomic_t`, `refcount_t`, TPM capability structs).

Dependencies are implicit in the generated type graph: this header supplies names and layouts that BPF C programs can include without pulling normal kernel headers. It assumes Clang/BPF-compatible C, Linux kernel integer/endian typedef conventions, and BTF-compatible struct/enum spelling. Some forward declarations are intentionally incomplete in this chunk, such as `struct buffer_head`, `struct dentry`, `struct file`, `struct folio`, and `struct ZSTD_DDict_s`.

Integration role: in libbpf CI/selftests, `vmlinux.h` acts as the compile-time mirror of kernel BTF so BPF programs can reference kernel types, enum constants, and field layouts for CO-RE-style compilation. The enums here are especially ABI-relevant because BPF programs may compare kernel state constants, netlink attributes, packet actions, perf formats, drop reasons, or subsystem statuses by numeric value.

Risks: this file is generated and kernel-version-sensitive. Manually editing constants, enum ordering, typedef widths, or packed attributes can silently break BPF verifier expectations, CO-RE relocation assumptions, or tests that depend on exact ABI values. Several enums contain aliases and sentinel/max values, negative constants, large unsigned values, and explicit narrow attributes such as `rw_hint __attribute__((mode(byte)))`; consumers should not assume monotonic, unique, or signed-int-safe values everywhere. The chunk is partial, so later struct completions and additional typedefs may be outside this view.

Study notes: treat this as data/schema surface, not handwritten library code. When debugging selftest compilation, look up whether the required kernel type or enum exists in this generated header and whether its spelling matches the BPF source. For behavioral meaning, trace back to the kernel subsystem header/source that emitted the BTF; this chunk only preserves declarations and numeric layout.

### Chunk 3: `chunk-a5941b1b1572-00003-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is a generated Linux kernel/BTF-derived header used by libbpf selftests to compile BPF programs against kernel type layouts. It contains declarations only: typedefs, structs, unions, packed ABI layouts, function-pointer tables, and kernel internal data structures. There is no executable logic in this slice.

Important symbols are mostly kernel ABI and BPF-facing types. The chunk includes synchronization primitives (`raw_spinlock`, `spinlock`, `rw_semaphore`, `mutex`, `lockdep_map`), EFI and boot structures (`efi_*`, `boot_params`, `setup_header`), ACPI object/table/resource models (`acpi_device`, `acpi_resource`, `aml_resource`, `acpi_table_*`), networking and socket state (`sk_buff`, `sock`, `Qdisc`, `bpf_sock`, `bpf_sock_ops`), block I/O structures (`bio`, `block_device`, `request_queue`-related blk-mq types), crypto API objects (`crypto_alg`, `aead_alg`, `ahash_alg`, `akcipher_alg`), and many BPF runtime/verifier structures (`bpf_map`, `bpf_prog`, `bpf_attr`, `bpf_link`, `bpf_map_ops`, `bpf_reg_state`, `bpf_func_state`, `bpf_iter_*`, `bpf_ctx_convert`).

The header depends on many primitive typedefs and enums defined outside this visible chunk, such as `atomic_t`, `u32`, `__u64`, `refcount_t`, `gfp_t`, `ktime_t`, `enum bpf_map_type`, `enum bpf_prog_type`, and many forward-declared kernel structs. It is designed to be consumed as a complete generated header, so this chunk alone is not self-sufficient.

Its integration role is ABI/type metadata support for BPF CO-RE and selftest compilation. Structures like `bpf_attr`, `bpf_map`, `bpf_prog`, `__sk_buff`, `xdp_md`, `bpf_sock_ops`, `bpf_link_info`, and `pt_regs` are especially relevant for verifier-facing tests, syscall attribute layout checks, context access tests, and relocation tests that depend on field names and offsets.

Risks are mainly layout drift and partial-type fragility. Many definitions expose exact kernel internals, bitfields, packed structs, zero-length arrays, flexible trailing storage, anonymous unions, and cacheline padding placeholders. Any regeneration from a different kernel can change offsets or field availability. Tests using these types should avoid assuming semantic behavior from this header alone; it provides compile-time layout visibility, not implementation guarantees.

Study notes: treat this file as generated ABI surface, not hand-maintained source. For BPF work, focus on the public/prog context structs, syscall union `bpf_attr`, map/program/link structures, and verifier state types. For binary tooling, pay attention to `__attribute__((packed))`, bitfields, endian-qualified fields, anonymous unions, and trailing `[0]` members because they directly affect layout and CO-RE relocation behavior.

### Chunk 4: `chunk-a5941b1b1572-00004-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is a partial slice of a generated Linux kernel `vmlinux.h` header used by libbpf selftest builds. It contains type declarations only: kernel structs, unions, typedefs, callback signatures, flexible-array layouts, packed ABI structs, bitfields, and opaque forward declarations. There is no executable logic in this chunk, but it is ABI-relevant because BPF CO-RE programs and tests can compile against these type layouts.

Important visible areas include BPF internals (`bpf_prog_info`, `bpf_prog_aux`, `bpf_map`-adjacent structs, verifier state/env structs, ring buffer structs, trampoline/link structs, BTF structs), networking and TC/devlink/ethtool types, cgroup/cpuset state, scheduler and CPU frequency/idle structs, DMA/dma-buf/fence machinery, filesystem types such as dentry/ext4/quotas, EFI/ELF/core dump structs, and x86 CPU/perf/debug-store layouts. Many structs expose function-pointer operation tables, such as `bpf_verifier_ops`, `bpf_struct_ops`, `devlink_ops`, `ethtool_ops`, `dma_device`, `dma_map_ops`, `dentry_operations`, `cpufreq_driver`, and `elevator_mq_ops`.

Dependencies are almost entirely type-level: declarations reference many kernel primitive typedefs and structs defined elsewhere in the same generated header, such as `u32`, `__u64`, `struct list_head`, `spinlock_t`, `atomic_t`, `refcount_t`, `struct callback_head`, `struct net_device`, `struct sock`, `struct btf`, and numerous enum types. The chunk also includes many flexible arrays (`data[0]`, `types[0]`, `buckets[0]`, `entries[0]`) and packed ABI structs, so consumers depend on exact compiler-compatible layout.

Integration role: this file lets BPF test programs compile without depending on host kernel headers. The BPF/BTF-heavy declarations are especially relevant to CO-RE relocations, verifier tests, tracing programs, struct_ops tests, cgroup hooks, socket/network hooks, and kernel data structure introspection. The non-BPF kernel structs broaden coverage for tests that reference kernel types through BTF.

Risks: because this is generated kernel ABI/type surface, manual edits are dangerous. Layout drift, missing padding, different bitfield ordering, changed flexible-array forms, or stale BTF-derived declarations can break CO-RE relocations or cause tests to compile against the wrong kernel model. The many `long: 64;` anonymous padding fields suggest architecture/config-specific layout capture; portability depends on using it with the matching selftest kernel assumptions. This chunk starts mid-struct and ends mid-`ext4_fs_context`, so analysis cannot determine file prologue, generation command, include guards, or full type completeness from this view alone.

Study notes: treat this as data generated from kernel BTF, not handwritten API design. For compiler-learning purposes, it is useful for studying C layout edge cases: anonymous unions/structs, bitfields, packed structs, zero-length arrays, function pointer tables, forward declarations, typedef aliases, nested operation structs, and kernel-style opaque ownership through pointers.

### Chunk 5: `chunk-a5941b1b1572-00005-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is a generated kernel type surface, not handwritten logic. It exposes C struct/union/typedef layouts used by libbpf/selftest builds, likely for BPF CO-RE compilation where field names, offsets, bitfields, flexible arrays, and packed attributes matter.

Important visible symbols include filesystem types (`ext4_inode`, `ext4_sb_info`, `ext4_super_block`, `file_operations`, `inode_operations`, `fs_context`, `fsnotify_group`, `fsverity_*`), memory/runtime types (`page`, `folio`, `fpstate`, `fpu`, `hrtimer_*`), tracing/probing types (`kprobe`, `ftrace_ops`, `ftrace_hash`, `trace_iterator`), networking/routing/offload types (`fib*`, `flow_*`, `ip*_hdr`, `inet_*`, `ipv6_*`, `geneve_*`, `ioam6_*`), io_uring internals and UAPI structures (`io_kiocb`, `io_ring_ctx`, `io_uring_sqe`, `io_uring_params`, buffer/resource structs), device subsystems (`hid_*`, `input_*`, `hpet_*`, `hwmon_*`, `iommu_*`, `ib_*` RDMA), and many UAPI-style ioctl/netlink payloads (`ifreq`, `fiemap`, `fsmap`, `futex_waitv`, `ipc_perm`).

There is no executable code in this chunk. Configuration appears as layout-bearing fields, operation tables, callback typedefs, and capability structs. Function pointer tables such as `file_operations`, `fb_ops`, `genl_ops`, `iommu_domain_ops`, `iommu_ops`, `ib_device_ops`, and `inode_operations` describe kernel subsystem interfaces but do not implement them here.

Dependencies are entirely type-level: this section relies on many earlier or external definitions such as `struct list_head`, `spinlock_t`, `atomic_t`, `refcount_t`, endian aliases (`__le32`, `__be16`), kernel integer aliases, `struct sk_buff`, `struct inode`, `struct net_device`, and enum values. Many structs contain forward-declared types or zero-length/flexible array members, so this chunk is only meaningful as part of the full generated `vmlinux.h`.

Integration role: this file lets BPF test programs compile against a frozen kernel type snapshot without including normal kernel headers. The visible declarations are ABI/binary-tooling relevant because BPF programs may reference fields for CO-RE relocation, tracing attachment context, map value interpretation, or kernel object inspection.

Risks: layout drift is the main hazard. Kernel-version changes to struct fields, bitfields, padding, anonymous unions, packed structs, or flexible arrays can break assumptions in BPF tests. Several types expose internal kernel-only structures rather than stable UAPI, so using them in tests should be limited to field reads that CO-RE can relocate. Bitfield ordering and anonymous padding (`long: 64`, `char: 1`) are especially sensitive. Zero-length arrays such as `entries[0]`, `data[0]`, and `cmd[0]` require careful bounds handling in any consuming code.

Study notes: treat this as generated reference data, not source to modify by hand. When reading BPF selftests that include this file, look for direct field access into the large subsystem structs above; those accesses explain why these declarations must be present. For compatibility-oriented tests, prefer verifying field existence and relocation behavior rather than assuming exact byte offsets unless the test is explicitly about ABI layout.

### Chunk 6: `chunk-a5941b1b1572-00006-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is a generated Linux kernel type snapshot, not hand-written logic. It defines struct/union/typedef layouts used by libbpf selftest builds, likely as the `vmlinux.h` type universe for BPF/CO-RE compilation. The visible range covers alphabetic kernel types from IR/IRQ through netfilter/nftables.

Important symbol groups include IRQ infrastructure (`irq_chip`, `irq_data`, `irq_desc`, `irq_domain`, `msi_desc`, `msi_msg`), filesystem/journaling (`journal_s`, `jbd2_*`, `linux_binprm`, `mount`, `mnt_namespace`), memory/MM (`mm_struct`, `mem_cgroup`, `memblock`, `mmu_gather`), KVM (`kvm`, `kvm_vcpu`, `kvm_run`, `kvm_x86_ops`), module loading (`module`, `load_info`, `kernel_symbol`), networking (`net`, `net_device`, `net_device_ops`, `neighbour`, `netlink_*`, `mptcp_*`), and netfilter/nftables (`nf_conn`, `nf_hook_entries`, `nft_table`, `nft_chain`, `nft_set`, `nft_expr_ops`).

Dependencies are entirely kernel-type oriented: `u32`, `__be32`, `atomic_t`, `spinlock_t`, `list_head`, `rb_node`, `xarray`, `timer_list`, `work_struct`, `struct device`, `struct sk_buff`, and many forward-declared kernel structs. The file relies on exact C layout constructs: anonymous unions/structs, bitfields, packed structs, zero-length/flexible arrays, function-pointer operation tables, cacheline padding fields, and endian-tagged integer typedefs.

Its integration role is ABI/layout support for tooling, not runtime behavior. BPF programs and selftests can refer to kernel structs such as `task_struct`-adjacent MM/network/KVM/netfilter state without including kernel headers directly. For CO-RE-style usage, these declarations provide field names and offsets that binary tooling can relocate against target BTF.

Risks are mostly layout and version risks. This header is kernel-version and architecture specific; structs like `net_device`, `mm_struct`, `kvm_vcpu_arch`, and `module` are large internal layouts that change frequently. Bitfields and anonymous unions require compiler-compatible interpretation. Many structs expose kernel internals rather than stable UAPI, so tests depending on deep fields can be fragile across kernel updates. Zero-length arrays such as `revmap[0]`, `data[0]`, and `priv[0]` also need careful bounds handling in any generated or verifier-facing code.

Study notes: treat this chunk as a type database. Focus on field layout, callback tables, and ownership relationships rather than algorithms. The densest integration surfaces here are `net_device_ops`, `kvm_x86_ops`, `nft_expr_ops`, `nft_set_ops`, `irq_chip`, and `mei_hw_ops`, because they reveal how kernel subsystems dispatch behavior through function-pointer vtables.

### Chunk 7: `chunk-a5941b1b1572-00007-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h` (chunk)

This chunk is part of a generated `vmlinux.h` header, not hand-written logic. Its purpose is to mirror kernel BTF type layouts so libbpf selftests and BPF programs can compile against concrete kernel structs without including in-tree kernel headers. The visible slice is an alphabetic run of type definitions spanning networking, device model, scheduler, security, IPC, storage, and tracing/perf internals.

Important symbols and configuration in this slice are layout-critical structs rather than behavior:
- Netlink and routing: `nh_config`, `nh_group`, `nh_res_table`, `nlattr`, `nla_policy`, `rtmsg`, `rtnl_link_ops`, `rtable`, `rt6_info`.
- Netdevsim and networking internals: `nsim_dev`, `nsim_fib_data`, `packet_sock`, `page_pool`, `proto`, `proto_ops`, `socket`, `sock_reuseport`, `softnet_data`.
- Device / bus model: `pci_bus`, `pci_dev`, `pci_driver`, `platform_device`, `platform_driver`, `phy`, `phy_device`, `phy_driver`, `ptp_clock`.
- Perf / tracing / scheduling: `perf_event_attr`, `perf_event`, `perf_buffer`, `ring_buffer_per_cpu`, `rq`, `sched_class`, `sched_entity`, `rt_rq`.
- Security / proc / SELinux: `proc_dir_entry`, `proc_ops`, `policydb`, `security_hook_list`, `selinux_state`, `sidtab`.
- SCTP stack: `sctp_association`, `sctp_chunk`, `sctp_transport`, `sctp_sock`.
- Storage / memory internals: `request`, `request_queue`, `page_pool`, `zone`, `pglist_data`, `shmem_inode_info`.

Dependencies are entirely on kernel type completeness and exact ABI-style layout. Many structs embed or point to other kernel structs declared elsewhere in the same generated header, use anonymous unions/bitfields, flexible arrays (`[0]`), and packing annotations such as `__attribute__((packed))`. This is especially relevant for types like `perf_event_attr`, `ptp_header`, `ntb_info_regs`, `sctp_paddrparams`, and the many networking message/layout structs.

Integration role: this header is a build artifact consumed by libbpf selftests, especially BPF CO-RE-style code that needs field names and offsets from a target kernel snapshot. In that role, the file is effectively binary-tooling metadata: selftests can reference kernel structs directly, while libbpf relocations or compile-time checks validate that expected fields exist.

Risks:
- Layout drift is the main hazard. Any regeneration against a different kernel/BTF can change field order, bitfields, padding, or flexible array handling.
- This file is architecture-sensitive: `long`, bitfield packing, and inserted padding members like `long: 64` matter for correctness.
- It is not a safe semantic contract. Presence of a field here does not mean BPF programs may legally dereference it on all kernels or verifier paths.
- Large embedded structs such as `pci_dev`, `perf_event`, `sctp_association`, and `rq` are particularly fragile for offset-based consumers.

Study notes:
- Read this file as a type map, not an implementation file.
- For BPF/selftest research, focus on structs that cross the UAPI/kernel boundary or are commonly probed: `nlattr`, `perf_event_attr`, `socket`, `sockaddr_*`, `pci_dev`, `phy_device`, `request_queue`.
- Treat pointer-rich and union-heavy structs (`perf_event`, `proto`, `security_hook_list`, `sctp_chunk`) as indicators of subsystem shape, not something to instantiate outside kernel context.
- The chunk’s alphabetical sweep makes subsystem clustering useful; otherwise the generated file is too broad to reason about linearly.

### Chunk 8: `chunk-a5941b1b1572-00008-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is a generated Linux kernel type-definition header used by libbpf/BPF selftest builds. It contains C declarations only: structs, unions, typedefs, packed layouts, bitfields, flexible arrays, callback signatures, and kernel ABI-facing data structures. There is no executable logic in this excerpt.

Important visible symbol groups:

- Kernel filesystem/process core: `struct super_block`, `super_operations`, `task_struct`, `thread_struct`, `vm_area_struct`, `vm_fault`, `vm_operations_struct`, `user_namespace`.
- Networking and traffic control: `tcp_sock`, `tcp_info`, `tcphdr`, `udphdr`, `udp_sock`, `tcf_proto`, `tc_action`, `tc_action_ops`, `tc_cls_bpf_offload`, `vlan_*`, `tun_*`, `veth_*`, `tls_*`, `vsock_transport`.
- Tracing/BPF-relevant data: `trace_event_raw_*`, `trace_event_data_offsets_*`, `tracepoint`, `trace_event_call`, `trace_array`, `trace_kprobe`, `trace_uprobe`, `tcx_link`, `bpf_prog` references, `bpf_local_storage`.
- Memory/time/scheduler internals: `timer_list`-adjacent types, `timekeeper`, `tick_sched`, `task_group`, NUMA/task delay fields, RCU callback/list structures.
- UAPI/ABI-like layouts: `statfs`, `statx`, `sysinfo`, `tcp_info`, `tpacket*`, `uffdio_*`, `user_desc`, `virtio_*`, `vlan_ioctl_args`, TPM wire structs with `__attribute__((packed))`.

Dependencies are entirely type-level. The declarations reference many kernel primitives and typedefs defined elsewhere in the same generated header or prior chunks: `__u*`, `__be*`, `atomic_t`, `list_head`, `rb_node`, `mutex`, `spinlock_t`, `ktime_t`, `struct sk_buff`, `struct sock`, `struct module`, and many enums. This chunk assumes those are already available.

Integration role: in libbpf selftests, `vmlinux.h` provides CO-RE/BTF-compatible kernel type layouts so BPF programs can compile against kernel structures without including kernel headers directly. The dense `trace_event_raw_*` and networking structs are especially relevant for tests attaching to tracepoints, kprobes, tc/XDP paths, socket hooks, and kernel memory/process metadata.

Risks and caveats:

- This is generated ABI/type surface, not hand-authored source. Manual edits would be fragile and likely overwritten.
- Layout-sensitive fields include bitfields, zero-length/flexible arrays, explicit padding, anonymous unions, and packed TPM/virtio structures. These are high-risk for consumers that assume offsets or sizes.
- Many structs are internal kernel implementation details, not stable UAPI. BPF CO-RE can adapt via BTF, but code should still guard optional fields and kernel-version differences.
- The excerpt starts and ends mid-file, so earlier typedefs/enums and later completions are unavailable here; do not treat this chunk as independently compilable.

Study notes: focus on how BPF programs use these definitions indirectly through field access. For tracepoints, pair `trace_event_raw_*` payload structs with their corresponding event names. For networking tests, `tcp_sock`, `sk_buff`-related callbacks, `tc_action`, `tcf_proto`, `tun`, `veth`, and `tls_context` are the most relevant visible structures. For process/memory probes, `task_struct`, `vm_area_struct`, `user_namespace`, and `trace_event_raw_sched_*` are key anchors.

### Chunk 9: `chunk-a5941b1b1572-00009-of-00009`

## `sources/libbpf/.github/actions/build-selftests/vmlinux.h`

This chunk is the tail of a large generated `vmlinux.h` header used by libbpf/BPF selftest builds. It exposes kernel BTF-derived C type layouts, callback typedefs, tracepoint prototypes, and BPF kfunc declarations so eBPF programs can compile against kernel data structures without including normal kernel headers.

Important visible symbols include many kernel networking, memory-management, scheduler, XDP/AF_XDP, XFRM/IPsec, x86 PMU/platform, workqueue, xattr, compression, and netfilter/Xtables structs. ABI-relevant examples include `struct xdp_desc`, `struct xdp_ring`, `struct xdp_sock`, `struct xsk_queue`, `struct xfrm_state`, `struct xfrm_policy`, `struct vxlanhdr`, `struct xt_entry_match`, and x86 perf structures such as `struct x86_pmu`.

The chunk also defines many function-pointer typedefs, especially `btf_bpf_*` helper signatures and `btf_trace_*` tracepoint callback signatures. These are integration-critical for BPF tracing programs because function signatures and struct layouts must match kernel BTF exactly for CO-RE relocation and verifier checks.

The `/* BPF kfuncs */` block conditionally declares weak `__ksym` externs unless `BPF_NO_KFUNC_PROTOTYPES` is defined. These include cgroup/stat helpers, key/signature helpers, BPF object allocation and reference helpers, task/cgroup acquire-release APIs, dynptr operations, iterator APIs, cpumask APIs, crypto helpers, filesystem/path/xattr helpers, conntrack/XFRM helpers, TCP congestion-control kfuncs, and XDP metadata helpers. The weak `__ksym` form lets BPF code reference kernel kfuncs while leaving actual availability to the target kernel/verifier.

Dependencies are almost entirely type-level: nearly every struct references kernel primitive typedefs and other structs defined earlier in the same header, such as `struct sk_buff`, `struct sock`, `struct bpf_map`, `struct task_struct`, `struct net_device`, `struct cgroup`, `struct pt_regs`, and fixed-width kernel aliases like `__u32`, `u64`, `__be16`, and `ktime_t`. The final `#pragma clang attribute pop` is guarded by `BPF_NO_PRESERVE_ACCESS_INDEX`, indicating this generated header likely wrapped types in Clang preserve-access-index attributes for CO-RE.

Integration role: this file is not handwritten application logic. It is a generated compile-time ABI surface for BPF selftests in the GitHub action. Tests that include it depend on exact field names, field order, bitfields, flexible arrays, packed attributes, and function prototypes. Regenerating it against a different kernel can intentionally change behavior and compile-time availability.

Risks: editing this manually is high-risk because even cosmetic-looking field changes can break CO-RE relocation, BPF verifier expectations, or selftest compilation. The chunk contains many zero-length arrays and anonymous padding fields generated from kernel layouts; these should not be “modernized.” The kfunc list is kernel-version-sensitive, so build failures may reflect a mismatch between this header and the selftest source expectations rather than ordinary C errors.

Study notes: treat this as ABI documentation generated from BTF, not as a conventional header to refactor. For compiler-learning purposes, useful features in this chunk include packed structs, bitfields, anonymous unions/structs, function-pointer typedefs, weak extern declarations with custom attributes, flexible/zero-length arrays, and conditional compilation around generated prototypes.
