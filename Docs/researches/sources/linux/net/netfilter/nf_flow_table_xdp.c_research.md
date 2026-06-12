# Research: sources/linux/net/netfilter/nf_flow_table_xdp.c

## Purpose
`nf_flow_table_xdp.c` maintains a small RCU-protected mapping from netdevices to flowtables for XDP integration when full hardware offload is not used.

## Important APIs/data structures
- `struct flow_offload_xdp` is the per-netdevice hash entry keyed by the netdevice pointer value.
- `struct flow_offload_xdp_ft` links one `nf_flowtable` to a device entry.
- `nf_flowtable_by_dev()` returns the first flowtable registered for a device under RCU.
- `nf_flow_offload_xdp_setup()` handles bind/unbind commands.

## Control flow
Bind allocates a flowtable link, finds or creates the device hash entry under `nf_xdp_hashtable_lock`, then appends the flowtable link with RCU list primitives. Unbind finds the device entry, removes matching flowtable links with `list_del_rcu()`, deletes the hash entry if empty, waits for RCU readers if the device entry is removed, and frees memory.

## Dependencies
The file depends on kernel hash tables, RCU list primitives, mutex locking, netdevice identity, and flow block bind/unbind commands.

## Integration points
`nf_flow_table_offload_setup()` delegates to `nf_flow_offload_xdp_setup()` when `nf_flowtable_hw_offload()` is false. XDP-side lookup code can call `nf_flowtable_by_dev()` under RCU to locate the registered flowtable for the ingress device.

## Risks
The key is the netdevice pointer address, so lifetime must be protected by bind/unbind ordering and RCU grace periods. The lookup returns the first flowtable even though the list can hold more than one; the comment states users are expected to bind a device to one flowtable. Allocation failure after creating the flowtable link must free it.

## Test/build signals
Runtime signals include successful bind/unbind without RCU warnings, correct lookup under RCU for a bound device, and no stale mapping after flowtable/device teardown. Build coverage should include XDP-capable flowtable configurations without hardware offload.
