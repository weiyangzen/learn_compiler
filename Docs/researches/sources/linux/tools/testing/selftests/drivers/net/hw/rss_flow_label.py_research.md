# Research: sources/linux/tools/testing/selftests/drivers/net/hw/rss_flow_label.py

## Purpose
This selftest validates RSS hashing on the IPv6 flow label and confirms that the flow-label hash field is not accepted for IPv4 flow types. It uses CPU distribution observed by sockets as a proxy for receive queue hashing.

## Important APIs and Data Structures
The script parses `ethtool -n ... rx-flow-hash` text into legacy `sdfntl` field letters, where `l` represents IPv6 flow label. It uses `socket.SO_INCOMING_CPU` to observe which CPU handled received UDP packets and `socat` to generate remote traffic.

## Control Flow
`test_rss_flow_label()` requires IPv6, two RX queues, no configured RPS/RFS, remote `auto_flowlabels=1`, and remote `socat`. It enables UDP6 flow-label hashing if necessary, sends packets over one socket expecting one CPU, sends packets over multiple sockets expecting multiple CPUs, disables flow-label hashing, and expects multi-socket traffic to collapse back to one CPU. `test_rss_flow_label_6only()` asserts that adding flow-label hashing to TCP4 fails and checks IPv4 flow types never display the flow-label field.

## Dependencies
The test needs Python 3.11+ for `SO_INCOMING_CPU`, IPv6, ethtool flow-hash programming, remote `socat`, default IPv6 auto-flow-label generation on the remote host, and an environment without preconfigured RPS/RFS.

## Integration Points
It verifies driver support for the IPv6 flow-label RSS input selector and protects the ethtool flow-hash ABI from leaking IPv6-only fields into IPv4 flow types.

## Risks
CPU observation is indirect and can be affected by IRQ affinity, queue-to-CPU mapping, or system traffic. The remote host must create different IPv6 flow labels for different sockets. Text parsing depends on ethtool output labels.

## Test and Build Signals
Passing signals are expected single-CPU and multi-CPU receive patterns plus rejection of `tcp4 ... l`. Skips occur for missing IPv6, missing `SO_INCOMING_CPU`, too few queues, configured RPS/RFS, remote auto-flow-label changes, or lack of device UDP6 flow-label support.
