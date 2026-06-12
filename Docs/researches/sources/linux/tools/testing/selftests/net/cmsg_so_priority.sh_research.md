# Research: sources/linux/tools/testing/selftests/net/cmsg_so_priority.sh

## Purpose
`cmsg_so_priority.sh` verifies that `SO_PRIORITY`, set by cmsg or setsockopt, maps into VLAN egress priority and can be observed by traffic-control flower filters.

## Important APIs and Data Structures
The script uses namespace `NS`, dummy base device `dummy1`, VLAN device `dummy1.10`, IPv4/IPv6 target addresses, static neighbors, and a `clsact` qdisc. `create_filter()` installs an egress flower filter matching VLAN priority, VLAN ethertype, destination IP, and protocol. JSON output from `tc -j -s` is parsed with `jq`.

## Control Flow
The script skips if `jq` is missing. It creates the namespace, dummy and VLAN devices, assigns addresses, enables ping group range, installs permanent neighbors, and adds `clsact`. For each IP family, protocol, and priority 0 through 7, it creates a matching filter, asserts its packet counter starts at zero, sends once with `cmsg_sender -Q`, expects the counter to reach one, sends once with `-P`, and expects the counter to reach two.

## Dependencies
It depends on `lib.sh`, `ip`, `tc`, `jq`, VLAN support, flower classifier support, dummy devices, and `cmsg_sender`. Raw and ICMP protocol cases may require sufficient privileges or ping group configuration.

## Integration Points
The script tests `cmsg_sender` options `-Q` for cmsg `SO_PRIORITY` and `-P` for setsockopt `SO_PRIORITY`. It observes results below IP routing by matching VLAN priority on egress.

## Risks
The skip message misspells the script name. Filter handles are generated numerically and must remain unique across nested loops. The test assumes one packet per send and stable `tc` JSON schema.

## Test and Build Signals
A pass prints `OK - All ... tests passed`. Missing `jq` exits with kselftest skip code 4. Any counter mismatch increments `FAILED_TESTS` and exits 1.
