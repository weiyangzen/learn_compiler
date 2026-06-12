# Research: sources/linux/include/linux/bpf-netns.h

## Purpose
This header defines the network-namespace BPF attachment API for netns-scoped programs such as flow dissector and socket lookup.

## Important APIs and Data Structures
- `to_netns_bpf_attach_type()` maps UAPI `BPF_FLOW_DISSECTOR` and `BPF_SK_LOOKUP` attach types to internal `NETNS_BPF_*` slots, returning `NETNS_BPF_INVALID` otherwise.
- `netns_bpf_mutex` serializes updates to netns BPF state.
- Active APIs under `CONFIG_NET` are `netns_bpf_prog_query()`, `netns_bpf_prog_attach()`, `netns_bpf_prog_detach()`, and `netns_bpf_link_create()`.
- Without `CONFIG_NET`, all operations return `-EOPNOTSUPP`.

## Control Flow
BPF syscall attach or link creation code maps the requested attach type to a netns slot, takes the netns update mutex in the implementation, and installs, removes, or queries the program in the target network namespace. Link creation binds the lifetime of the attachment to a `struct bpf_link`.

## Dependencies
The header includes `linux/mutex.h`, `net/netns/bpf.h`, and UAPI BPF definitions. It forward declares `union bpf_attr` and `struct bpf_prog`, and all real operations depend on `CONFIG_NET`.

## Integration Points
It integrates the BPF syscall layer with per-network-namespace BPF storage, flow dissector hooks, socket lookup hooks, and BPF link infrastructure.

## Risks
Only two attach types are valid here; callers must reject other types after mapping. Netns updates require consistent mutex use to avoid races with packet/socket lookup paths. Disabled networking builds must see clean `-EOPNOTSUPP` behavior without pulling in network implementation symbols.

## Test/Build Signals
Build with and without `CONFIG_NET`. Runtime signals include BPF flow dissector and sk_lookup attach/query/detach selftests, link lifetime tests, namespace teardown with attached programs, and concurrent update tests around `netns_bpf_mutex`.
