# Research: sources/linux/tools/testing/selftests/tc-testing/tc-tests/actions/ct.json

## Purpose
`ct.json` is a tc-testing catalog for the connection-tracking `ct` action. It validates action creation with clear/commit/zone/mark/label/nat options, cookie handling, deletion/listing/flushing, packet counter behavior, and attaching `act_ct` to a shared block.

## Important APIs/Data Structures
The file contains 22 JSON test objects with categories including `actions`, `ct`, and for one case `scapy`. Fields follow the tdc schema with setup, `cmdUnderTest`, expected exit, verify command, regex match/count, and teardown. One test includes a `scapy` block for packet injection and counter verification.

## Control Flow
Most cases flush ct actions, run a `tc actions add/replace/delete/list/flush action ct ...` command, then verify by inspecting tc action output. NAT cases cover source/destination address and port syntax. The scapy case sets up packet-processing state, injects traffic after execution through the scapy plugin, and verifies packet counters.

## Dependencies
The catalog depends on iproute2 `tc`, kernel act_ct and conntrack/NAT support, optional scapy for the packet test, tdc substitutions, and packet-capable test interfaces where filter/block cases run.

## Integration Points
It integrates with `scapyPlugin.py` for traffic-generation coverage and with the common tdc action test harness for declarative command validation.

## Risks
Connection tracking and NAT features are kernel-configuration sensitive. Packet-counter tests can be timing- or environment-sensitive. Regexes must account for tc output details such as labels, marks, NAT formatting, cookies, and shared-block reporting.

## Test/Build Signals
Pass confirms ct action parser/kernel behavior and visible tc state for the covered options. Scapy-related failures may indicate plugin/import/interface issues rather than core ct action regressions.
