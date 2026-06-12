# Research: sources/linux/tools/testing/selftests/net/broadcast_ether_dst.sh

## Purpose
This shell selftest ensures IPv4 broadcast packets are emitted with Ethernet destination `ff:ff:ff:ff:ff:ff`.

## Important APIs/Data Structures
It defines client/server namespaces, client and gateway IPv4 addresses, capture/output temp files, and uses helpers from `lib.sh`. Tools include `ip`, `arp`, `ping`, `tcpdump`, `awk`, and `slowwait`.

## Control Flow
Setup creates client/server namespaces connected by a veth pair, assigns the client address, adds a default route via a synthetic gateway, and installs a static ARP entry for that gateway. The test starts tcpdump in the client namespace, waits until it is listening, sends a broadcast ping to `255.255.255.255`, waits for capture completion, reads the captured packet, and compares the Ethernet destination field with the broadcast MAC.

## Dependencies
It requires root, tcpdump, network namespaces, veth, ping broadcast support, and static ARP command availability.

## Integration Points
The top-level net Makefile runs it as a test program. It validates L2 destination selection for broadcast IPv4 traffic.

## Risks
The capture is timing-sensitive and uses a two-second timeout. Temporary files are removed in cleanup, and tcpdump output parsing assumes its text field order.

## Test/Build Signals
Pass prints `[ OK ]` and exits with `ksft_pass`. Missing tcpdump skips. Failure prints the observed Ethernet destination.
