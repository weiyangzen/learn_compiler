# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/lwt_reroute.c

## Purpose
Tests LWT xmit BPF rerouting by packet mark and verifies robustness when qdisc drops occur. Like redirect coverage, it is a regression test for kernel crash-prone paths.

## Important APIs/data structures
Uses `test_lwt_reroute.bpf.o` section `lwt_xmit`, a tun device, fwmark rule/table 100 routing, `wait_for_packet()`, `SO_TXTIME`, `SCM_TXTIME`, and `fq` qdisc configuration.

## Control flow
A worker thread runs namespace-isolated subtests. Setup creates `tun0`, dummy `link_err`, an LWT route for `10.0.0.0/24`, a fwmark rule keyed by the tun ifindex, and a default route in table 100. The normal test pings `10.0.0.<ifindex>` and expects an ICMP packet on tun. The qdisc-drop test installs an `fq` qdisc with low limits and sends delayed UDP packets to overflow it; success is no crash and no assertion failure.

## Dependencies
Requires netns/tuntap privileges, `ip`, `tc`, ping, LWT BPF route support, and the compiled BPF object.

## Integration points
Exercises BPF LWT reroute behavior through Linux policy routing and qdisc error handling.

## Risks
The test can crash kernels with regressions. Timing-sensitive packet capture and qdisc overflow depend on scheduler/network behavior. Fixed namespace/device names are isolated by the helper thread.

## Test/build signals
Passing signals are capture of the rerouted ICMP packet in the normal test and successful completion of the qdisc-drop stress path.
