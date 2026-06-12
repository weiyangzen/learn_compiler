# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_nat_zones.sh

## Purpose
This shell selftest validates NAT source port reallocation when many clients share identical addresses and source ports but are isolated with conntrack zones. It stresses tuple collision handling across many namespaces.

## Important APIs/Data Structures
The topology has a gateway namespace `gw`, server namespace `srv`, and up to `maxclients` client namespaces. All clients use the same IPv4/IPv6 addresses. Nftables maps `iiftomark` and `iiftozone` translate ingress interface names into packet marks and conntrack zones. Dynamic sets `inicmp`, `inflows`, and `inflows6` count observed ICMP and TCP flows.

## Control Flow
The script saves neighbor GC sysctls, creates a gateway/server link, then creates many client veth pairs and policy routing tables. It installs nft rules that set conntrack zone before conntrack processing, mark packets by ingress interface, masquerade outbound traffic, and restore reply marks from conntrack. It verifies ICMP counters for every client and, if `socat` is present, runs parallel TCP clients to the shared server.

## Dependencies
It sources `lib.sh` and requires `nft`, `conntrack`, `ip`, `ping`, `sysctl`, and optionally `socat`. It also depends on network namespaces, veth devices, nft maps/dynamic sets, conntrack zones, NAT masquerade, IPv4/IPv6 forwarding, and policy routing by fwmark.

## Integration Points
This integrates netfilter NAT, conntrack zone assignment, and Linux routing policy database behavior. `KSFT_MACHINE_SLOW=yes` reduces client count for slower test machines.

## Risks
The test creates many namespaces and routes, so it can hit resource limits or neighbor table limits; it temporarily raises GC thresholds and restores them in cleanup. Parallel clients and exact nft counter checks can be timing-sensitive.

## Test/Build Signals
Successful ICMP coverage prints `PASS: ping test from all ... namespaces`; TCP checks print additional pass/fail messages. Missing `socat` produces a skip only for the TCP part if earlier checks passed.
