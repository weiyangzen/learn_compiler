# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_tc_edt.c

## Purpose
This test validates BPF-based TC earliest-departure-time flow shaping by measuring TCP throughput across veths in separate namespaces against a target rate.

## Important APIs/data structures
It uses `test_tc_edt` skeleton, constants for server/client namespaces and addresses, and `TARGET_RATE_MBPS`, `TX_BYTES_COUNT`, and `RATE_ERROR_PERCENT`. Network helper functions create servers, clients, and transfer data.

## Control flow
`test_tc_edt()` opens/loads the skeleton, calls `setup()`, runs `run_test()`, then cleans namespaces and destroys the skeleton. `setup()` creates client/server netns, creates a veth pair, assigns addresses, adds an `fq` qdisc on server veth2, attaches the TC BPF program, and writes the target bit rate to BSS. `run_test()` starts a TCP server in the server namespace, connects from the client namespace, sends/receives one megabyte, computes Mbps from elapsed time, and asserts the rate error is within threshold.

## Dependencies
Dependencies include `ip` and `tc`, namespace privileges, `fq` qdisc support, `network_helpers.h`, libm `fabs`, and `test_tc_edt.skel.h`.

## Integration points
The file combines TC attach, netns/veth setup, BPF-controlled packet timing, and real socket throughput measurement.

## Risks
Throughput timing can be noisy under loaded systems or virtualized environments. Cleanup is skipped if setup assertion returns early after skeleton load, so namespace residue is a practical failure risk.

## Test/build signals
Pass requires namespace setup, TC attach, successful data transfer, and measured rate error no greater than two percent.
