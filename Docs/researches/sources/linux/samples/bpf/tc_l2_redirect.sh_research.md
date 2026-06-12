# Research: sources/linux/samples/bpf/tc_l2_redirect.sh

## Purpose
- End-to-end shell test for tc BPF programs that redirect L2 traffic into IPv4 or IPv6 tunnel devices and validate forwarding between network namespaces.

## Important APIs/Data Structures
- `config_common()` creates namespaces, veth pairs, addresses, routes, tunnel devices in `ns2`, and tc clsact ingress programs.
- `l2_to_ipip()` and `l2_to_ip6tnl()` install the tunnel under test, attach ingress or egress redirect sections, update the pinned map, and run pings.
- `cleanup()` deletes namespaces, links, tunnel devices, restores sysctls, and removes `/sys/fs/bpf/tc/globals/tun_iface`.
- `TC`, `IP`, `REDIRECT_USER`, and `REDIRECT_BPF` allow command and object path overrides.

## Control Flow
- The script saves host `rp_filter`, IPv6 forwarding, and IPv6 disable settings before any network changes.
- For each selected test name and direction, it builds the topology, attaches `drop_non_tun_vip`, forwarding, and redirect BPF sections with `tc filter add ... bpf da obj`.
- It updates the globally pinned `tun_iface` array with the external tunnel interface index by invoking `tc_l2_redirect`.
- IPv4 and IPv6 pings from `ns1` to VIP addresses prove the redirect path; egress mode also tests host-originated traffic.
- Each case calls `cleanup()` before printing `OK`.

## Dependencies
- Depends on privileged `ip`, `tc`, sysctl access, network namespaces, veth, `ipip`, and `ip6tnl` support.
- Requires the matching `tc_l2_redirect_kern.o` BPF object and `tc_l2_redirect` user map updater.
- Uses `/sys/fs/bpf/tc/globals/tun_iface` as the pinned map path created by tc map pinning.

## Integration Points
- Integrates the kernel BPF sections `l2_to_iptun_ingress_forward`, `l2_to_iptun_ingress_redirect`, `l2_to_ip6tun_ingress_redirect`, and `drop_non_tun_vip`.
- The script is a functional harness for the C user updater and kernel tc classifier object in the same sample group.
- The namespace topology models a client namespace, service namespace, and host-side tunnel endpoint.

## Risks
- The test mutates host networking and sysctls; interrupted runs can leave namespaces, qdiscs, or sysctl values stale despite the cleanup trap style.
- It assumes specific addresses and VIP ranges that can collide with an existing lab environment.
- Failure can be caused by missing kernel modules, disabled IPv6, permission restrictions, or absent bpffs/tc BPF support.

## Test/Build Signals
- Passing cases print `l2_to_ipip ingress: OK`, `l2_to_ipip egress: OK`, and corresponding IPv6 tunnel messages.
- Ping, tc, ip, or map-update command failures abort the script because it runs with `set -e` semantics after cleanup setup.
- Build signal is that `tc_l2_redirect_kern.o` and `tc_l2_redirect` exist and can be loaded by tc/user-space.
