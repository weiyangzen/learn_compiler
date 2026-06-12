# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_fib.sh

## Purpose
`nft_fib.sh` tests nftables `fib` expression behavior for reverse-path filtering, address type classification, policy routing, loopback handling, and VRF interactions across IPv4 and IPv6.

## Important APIs/Data Structures
The primary topology is `ns1 <-> nsrouter <-> ns2` with IPv4 and IPv6 subnets. The script defines ruleset loaders for rpfilter-style drops, input checks, policy-based routing, type classification, and VRF dynamic-set collection. It validates nft counters and dynamic set elements for `fib ... oif` and `fib ... type` results.

## Control Flow
The script configures routing and forwarding, installs rpfilter rules, confirms valid pings are not dropped, tests loopback packets, changes ns1 addressing to create expected drops, configures policy routing and verifies forward checks, tests `fib type` under policy and default routing, then extends the router with dummy/VRF devices and validates fib results before and after enslaving the ingress veth to the VRF.

## Dependencies
It requires `nft`, `ip`, ping, IPv6, veth, optional dummy and VRF device support, sysctl access to `net.netfilter.nf_log_all_netns`, and dmesg access for logged drop detection.

## Integration Points
This test exercises nftables route lookups against the kernel FIB under normal routing, policy routing tables, local routes, and VRF-specific lookups.

## Risks
The VRF section is complex and sensitive to route table state and duplicate hook traversal. It temporarily changes `nf_log_all_netns` and restores it in cleanup. dmesg log matching may be affected by prior failed runs, which the script warns about.

## Test/Build Signals
Pass messages cover no unwanted drops, loopback preservation, policy routing, fib type matching, and VRF address type matching. Counter or set mismatches print nft state and set `ret=1`; unsupported VRF/dummy features skip that section.
