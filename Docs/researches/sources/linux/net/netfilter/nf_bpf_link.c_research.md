# Research: sources/linux/net/netfilter/nf_bpf_link.c

## Purpose
`nf_bpf_link.c` implements BPF link attachment for netfilter hooks. It lets a BPF program of netfilter type run from selected IPv4 or IPv6 netfilter hook points, optionally enabling IP defragmentation before the program executes, and supplies verifier context access rules for `struct bpf_nf_ctx`.

## Important APIs/Data Structures
`struct bpf_nf_link` embeds `struct bpf_link`, stores `struct nf_hook_ops`, tracks the owning net namespace, and optionally holds a referenced `struct nf_defrag_hook`. `bpf_nf_link_attach()` is the main attach entry point. `nf_hook_run_bpf()` builds a `struct bpf_nf_ctx` containing `skb` and `nf_hook_state` and calls `bpf_prog_run_pin_on_cpu()`.

The file defines `bpf_nf_link_lops` for release, deferred deallocation, detach, fdinfo display, link-info fill, and unsupported program update. It also defines `netfilter_prog_ops` and `netfilter_verifier_ops`; verifier access is restricted to read-only `skb` and `state` fields, exposed as trusted BTF pointers.

## Control Flow
Attachment validates that no generic link flags are set, checks protocol family, hook number, priority, and netfilter flags through `bpf_nf_check_pf_and_hooks()`, allocates a `bpf_nf_link`, initializes netfilter hook metadata, primes the BPF link, optionally enables IPv4 or IPv6 defragmentation, registers the net hook, tracks the namespace, and settles the link fd.

Release and detach converge through `bpf_nf_link_release()`, which atomically marks the link dead, unregisters the hook, disables defrag, and releases the namespace reference. Defrag enablement obtains the current defrag hook under RCU, requests the module if missing, takes a module reference, invokes the hook's per-net enable callback, and stores the hook for later disable.

## Dependencies
The implementation depends on BPF link infrastructure, BTF lookup helpers, netfilter hook registration, net namespace tracking, module loading, RCU, and optional `CONFIG_NF_DEFRAG_IPV4`/`CONFIG_NF_DEFRAG_IPV6`. It also uses UAPI netfilter priority constants to reject unsafe priorities around first/last and defrag ordering.

## Integration Points
The file bridges user-created BPF links to the netfilter hook system. Attached programs receive a typed context and return netfilter verdicts. Defrag integration ensures programs that request `BPF_F_NETFILTER_IP_DEFRAG` run after the appropriate defragmentation priority and hold the defrag module while active.

## Risks
Priority validation is critical because a program running before defrag cannot safely request defrag, and a program at final confirmation priority could disrupt conntrack confirmation ordering. Link release must be idempotent because detach and fd close can race. Module references and per-net defrag enable/disable calls must stay paired. The source contains a duplicated `bpf_nf_check_pf_and_hooks(attr)` call in attach; functionally redundant, but it is a maintenance signal.

## Test/Build Signals
Build coverage requires BPF, netfilter BPF link support, and optionally defrag modules. Useful runtime signals include successful attach/detach for IPv4 and IPv6 hooks, rejection of invalid families, hooks, priorities, and flags, fdinfo/link-info reporting, verifier rejection of writes or invalid context offsets, and defrag module load/unload reference balance.
