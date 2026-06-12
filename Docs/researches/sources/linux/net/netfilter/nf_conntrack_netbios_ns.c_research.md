# Research: sources/linux/net/netfilter/nf_conntrack_netbios_ns.c

## Purpose
`nf_conntrack_netbios_ns.c` implements a small helper for NetBIOS name service broadcast traffic. It tracks locally originated UDP port 137 name-service requests by delegating to generic broadcast helper logic that creates a short-lived expectation for replies from the destination network.

## Important APIs/Data Structures
- `HELPER_NAME` is `netbios-ns`, and `NMBD_PORT` is UDP port `137`.
- Module parameter `timeout` controls the master/reply expectation lifetime and defaults to three seconds.
- `exp_policy` allows one expected reply flow and receives the configured timeout during init.
- `netbios_ns_help()` is the helper callback and simply calls `nf_conntrack_broadcast_help(skb, ct, ctinfo, timeout)`.
- `helper` is a single IPv4 UDP conntrack helper for source port 137.

## Control Flow
- Module init sets `exp_policy.timeout` from the module parameter and registers the helper.
- For matching packets, `netbios_ns_help()` delegates all packet-specific logic to `nf_conntrack_broadcast_help()`.
- Module exit unregisters the helper.

## Dependencies
- Conntrack helper and expectation infrastructure.
- Generic broadcast tracking helper `nf_conntrack_broadcast_help()`.
- IPv4 UDP matching through the helper tuple.

## Integration Points
- Registers helper alias `netbios-ns` and legacy alias `ip_conntrack_netbios_ns`.
- Integrates with the common helper registry through `nf_conntrack_helper_register()` and `nf_conntrack_helper_unregister()`.
- The expectation policy determines how many broadcast replies can be related and how long they remain valid.

## Risks
- This helper is IPv4-only and bound to UDP source port 137.
- It relies entirely on generic broadcast helper behavior; any protocol-specific validation beyond the port number is intentionally absent.
- A very long timeout would widen the window for matching broadcast replies; a very short timeout may miss slow responses.

## Test/Build Signals
- Module load should register a single helper with name `netbios-ns`; unload should remove it cleanly.
- Runtime tests should send local NetBIOS name-service broadcasts and verify one short-lived expectation for replies.
- Configuration tests should vary `timeout` and confirm both master refresh and expectation lifetime follow the parameter.
