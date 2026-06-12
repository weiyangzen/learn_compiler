# Research: sources/linux/tools/testing/selftests/net/link_netns.py

## Purpose
`link_netns.py` tests `link-netnsid` behavior for rtnetlink link creation and notifications across network namespaces. It validates that device, link, and peer namespace references produce expected `link_netnsid` metadata and do not leak unwanted notifications.

## Important APIs/Data Structures
- `LINK_NETNSID = 100` is the explicit namespace ID used in test cases.
- `test_event` subscribes to rtnetlink link notifications and asserts no unexpected queued notifications.
- `validate_link_netns(netns, ifname, link_netnsid)` parses `ip -d -j link show` output.
- `test_link_net` covers link types such as `ipvlan`, `macsec`, `macvlan`, VLAN, GRE/VTI/IPIP/IP6 tunnel types, and xfrm.
- `test_peer_net` covers peer devices `vxcan`, `netkit`, and `veth`.

## Control Flow
`main` runs three tests through `ksft_run`. Each test creates temporary namespaces with context managers, assigns a namespace ID where needed, creates links with combinations of `netns`, `link-netns`, and peer namespace arguments, validates JSON metadata, and deletes created links.

## Dependencies
It depends on `lib.py` helpers, `iproute2` JSON output, YNL rtnetlink support, and kernel support for the tested link types. It requires network namespace and link creation privileges.

## Integration Points
The script demonstrates use of `NetNS`, `NetNSEnter`, `RtnlFamily`, `ip`, and `ksft_true` from the Python net helper package.

## Risks
Some link types may be unavailable if kernel modules or config options are missing. The expected fallback behavior differs for tunnel-like devices, so table maintenance must track kernel semantics. Notification timing uses a fixed sleep before queue checks.

## Test/Build Signals
Successful execution emits three KTAP cases and exits zero. Failures are assertion failures with messages naming the link type or notification issue.
