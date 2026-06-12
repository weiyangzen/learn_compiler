# Research: sources/linux/tools/testing/selftests/tc-testing/creating-testcases/scapy-example.json

## Purpose
`scapy-example.json` demonstrates tc-testing cases that use the scapy plugin to inject packets and verify packet counters. It documents how JSON test cases can include a `scapy` block in addition to normal tc command fields.

## Important APIs/Data Structures
The file is a JSON array of two test objects with category values including `actions` and `scapy`. Each case sets up ingress qdisc/filter state, runs a flower filter with a `gact` action, includes scapy packet data with `iface`, `count`, and `packet`, then verifies packet counts through tc output matching.

## Control Flow
The runner sets up veth/qdisc/filter state, executes the command under test, then the scapy plugin sends packets after execution. Verification checks whether the expected packet count appears in tc stats. One case expects matching source IP traffic; the other demonstrates a wrong-count or negative validation scenario.

## Dependencies
It depends on the tdc runner, namespace setup if enabled, `scapyPlugin.py`, Python scapy, iproute2 `tc`, packet-capable test interfaces, and kernel flower/gact support.

## Integration Points
The file is an authoring example for plugin-driven tests. It shows the contract consumed by `scapyPlugin.py` and complements the plugin documentation.

## Risks
The scapy packet expression is evaluated by the plugin, so malformed or unsafe packet strings are risky. Packet timing and interface names must match the test namespace configuration or verification will be flaky.

## Test/Build Signals
Parse success plus successful scapy import are prerequisites. Runtime pass requires tc stats to reflect the injected packet count expected by `matchPattern` and `matchCount`.
