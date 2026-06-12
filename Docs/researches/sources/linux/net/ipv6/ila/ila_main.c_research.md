# Research: sources/linux/net/ipv6/ila/ila_main.c

## Purpose
`ila_main.c` is the top-level module entry for IPv6 ILA. It registers the ILA generic-netlink family, per-network-namespace state, and lightweight tunnel support, then unwinds those registrations on failure or module exit.

## Important APIs/data structures
The file defines `ila_nl_policy`, `ila_nl_ops`, global `ila_net_id`, and `ila_nl_family`. Per-net hooks are grouped in `ila_net_ops`. Netlink commands map to xlat handlers for add, delete, flush, get, dump start, dump, and dump done.

## Control flow
`ila_init()` registers per-net device state first, registers the generic-netlink family second, then registers lwtunnel encapsulation third. Failures unwind in reverse order. `ila_fini()` unregisters lwtunnel ops, the generic-netlink family, and per-net state. Per-net init/pre-exit/exit delegate to xlat lifecycle helpers declared in `ila.h`.

## Dependencies
Dependencies include generic netlink, per-net generic state, ILA xlat implementation outside this subset, ILA lwtunnel registration, and UAPI command/attribute definitions.

## Integration points
User space talks to `ILA_GENL_NAME` commands through the registered family. Network namespace setup allocates `struct ila_net`. Route-based translation is enabled through `ila_lwt_init()`. Mapping-table behavior is delegated to the unlisted xlat implementation.

## Risks
Registration order matters because generic-netlink commands depend on per-net xlat state and lwtunnel behavior depends on common ILA helpers. `parallel_ops = true` means command handlers must provide their own synchronization in xlat code. The xlat file is not in this work item, so command semantics cannot be fully audited here.

## Test/build signals
Build signals are successful `register_pernet_device()`, `genl_register_family()`, and `ila_lwt_init()`. Tests should cover init failure unwind at each stage, namespace create/delete, generic-netlink command permissions and dump callbacks, module exit ordering, and coexistence with lwtunnel route configuration.
