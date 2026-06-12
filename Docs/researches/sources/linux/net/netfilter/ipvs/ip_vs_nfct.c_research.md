# Research: sources/linux/net/netfilter/ipvs/ip_vs_nfct.c

## Purpose

`ip_vs_nfct.c` integrates IPVS with netfilter connection tracking. It updates conntrack reply tuples for IPVS NAT, confirms conntrack entries, creates expectations for related connections, and drops conntrack state when IPVS connections terminate.

## Important APIs/Data Structures

- `ip_vs_update_conntrack()` alters an unconfirmed conntrack reply tuple for IPVS masquerading.
- `ip_vs_confirm_conntrack()` delegates confirmation to `nf_conntrack_confirm()`.
- `ip_vs_nfct_expect_callback()` adjusts reply tuples for expected related connections.
- `ip_vs_nfct_expect_related()` allocates and initializes conntrack expectations.
- `ip_vs_conn_drop_conntrack()` finds and kills the conntrack entry matching an IPVS connection.

## Control Flow

For NAT connections, `ip_vs_update_conntrack()` obtains the skb conntrack, rejects confirmed/dying/non-NAT/one-packet entries, and only adjusts original-direction conntracks. It adds TCP sequence adjustment extension when an IPVS application helper may rewrite payloads, then changes the reply tuple to match either real-server-to-client or virtual-server-to-client expectations depending on direction.

Related connection handling creates conntrack expectations with optional wildcard source ports. When conntrack instantiates an expected connection, the callback tries to match it against IPVS outbound or inbound connection tables and alters the reply tuple accordingly for NAT. Connection teardown can construct the original tuple and kill the matching conntrack immediately.

## Dependencies

- Uses netfilter conntrack core, expectations, sequence adjustment, helpers, and zones.
- Depends on IPVS connection lookup, connection parameters, forwarding method flags, and address helpers.
- Uses default conntrack zone `nf_ct_zone_dflt` for dropping conntrack entries.

## Integration Points

- IPVS packet paths call `ip_vs_update_conntrack()` before conntrack confirmation.
- IPVS application helpers such as FTP can call `ip_vs_nfct_expect_related()` for related data connections.
- IPVS connection expiration can call `ip_vs_conn_drop_conntrack()` to remove matching conntrack state.

## Risks

- The file intentionally alters only NAT (`IP_VS_CONN_F_MASQ`) connections; non-NAT forwarding methods rely on normal conntrack behavior.
- Sequence adjustment extension allocation failure causes update to return early.
- Expectation correctness depends on matching IPVS connection tuples and conntrack helper modules already being installed.
- Killing conntrack by tuple uses the default zone; non-default zone use would need explicit handling elsewhere.

## Test/Build Signals

- Builds with IPVS conntrack support and netfilter conntrack dependencies.
- Tests should cover NAT tuple alteration before confirmation, related FTP-style expectations in both directions, and conntrack removal when IPVS connections end.
- Debug output includes old and new tuples, expectation tuples, and drop results.
