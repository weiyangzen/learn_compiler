# Research: sources/linux/tools/testing/selftests/net/ip6_gre_headroom.sh

## Purpose
This shell selftest checks that IPv6 GRE-like tunnel netdevices reserve enough headroom for the first mirrored packet. The observable pass condition is that the kernel does not crash or panic while mirroring traffic into `ip6gretap` and `ip6erspan` devices.

## Important APIs and Data Structures
The script creates veth pairs `h1/swp1` and `h3/swp3`, a VRF `vh3`, an `ip6erspan` device `er6`, and an `ip6gretap` device `gt6`. `test_headroom()` installs a `tc` ingress `matchall` filter with a `mirred egress mirror` action to the selected tunnel.

## Control Flow
`setup_prepare()` creates and configures the links, addresses, VRF, tunnels, and `clsact` qdisc. For each tunnel type, `test_headroom()` mirrors one ping from `h1` through the tunnel and then deletes the filter. Cleanup removes all created links.

## Dependencies
It depends on bash, iproute2, `tc`, ping, IPv6 GRE/ERSPAN tunnel support, VRF support, and privileges to create links and qdiscs.

## Integration Points
The test targets the kernel transmit path reached by tc mirroring into IPv6 tunnel devices. It is standalone and does not use `lib.sh`.

## Risks
The test does not inspect packet delivery; its success criterion is lack of crash plus command success. Cleanup assumes all links exist, so partial setup failure can cause noisy deletion errors.

## Test/Build Signals
There is no build step. Each successful tunnel run prints `TEST: <type> headroom [PASS]`; any setup, tc, or ping command failure exits nonzero under normal shell error behavior.
