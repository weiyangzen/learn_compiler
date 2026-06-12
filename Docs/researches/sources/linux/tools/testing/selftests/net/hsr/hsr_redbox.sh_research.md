# Research: sources/linux/tools/testing/selftests/net/hsr/hsr_redbox.sh

## Purpose
Tests HSR RedBox behavior, where one HSR node has an interlink to a standard Ethernet bridge/SAN segment. The test validates connectivity between HSR nodes and SAN nodes.

## Important APIs/data structures
Functions are `do_complete_ping_test` and `setup_hsr_interfaces`. It creates namespaces `ns1` through `ns5`, HSR devices `hsr1` and `hsr2`, an interlink `ns2eth3`, bridge `ns3br1`, SAN interfaces `ns4eth1`/`ns5eth1`, and IPv4 `100.64.0.*` addresses.

## Control flow
The script checks prerequisites, creates five namespaces, installs cleanup, builds an HSRv1 RedBox topology, waits for management frame processing with `sleep 5`, then performs short and long ping checks across HSR and SAN paths.

## Dependencies
It sources `hsr_common.sh` and uses `ip`, HSR interlink support in iproute2, bridge support, namespaces, and ping helpers.

## Integration points
This is the selftest coverage for HSR interlink/RedBox integration with normal bridged Ethernet segments.

## Risks
If `ip link help hsr` lacks `INTERLINK`, the script exits zero after printing a message rather than using kselftest skip semantics. The fixed sleep may be insufficient on slow systems or excessive on fast ones.

## Test/build signals
Success is all short and long pings passing, followed by `INFO: All good.` and exit status `ret`.
