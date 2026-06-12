# Research: sources/linux/tools/testing/selftests/net/forwarding/tc_flower_router.sh

## Purpose
This selftest validates flower `indev` matching on egress of a routed port. It confirms that packets routed out the same egress interface can be distinguished by their original ingress interface.

## Important APIs/Data Structures
`ALL_TESTS` contains `match_indev_egress_test`. The topology uses three hosts and a three-port router, with clsact on `$rp3`. The test installs two egress flower filters on `$rp3`, each matching `indev` `$rp1` or `$rp2` and destination `192.0.3.1`.

## Control Flow
Setup creates host routes, router addresses, clsact, MAC variables, and enables forwarding. The test sends one packet from H1 and one from H2 toward H3, checking that only the filter matching the packet's ingress router port is hit. It only runs after `tc_offload_check` succeeds and then uses `skip_sw`.

## Dependencies
It sources `tc_common.sh` and `lib.sh`, and requires `tc flower` egress `indev` support, mausezahn, routing/VRF helpers, and optional tc offload support.

## Integration Points
The file targets preservation of ingress-device metadata across routing into egress tc classification. That is an important classifier integration point for router pipelines and offloaded forwarding.

## Risks
The test is offload-gated and may skip on systems without supported hardware/software offload signaling. Some datapaths may not preserve `indev` metadata to egress. Counter checks assume exactly one packet per generated flow.

## Test/Build Signals
Signals are tc counter assertions and a `log_test` for the indev egress match. The script exits through `EXIT_STATUS`, with no build step.
