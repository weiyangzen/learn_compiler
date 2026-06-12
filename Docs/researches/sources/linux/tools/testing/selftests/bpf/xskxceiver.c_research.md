# Research: sources/linux/tools/testing/selftests/bpf/xskxceiver.c

## Purpose
`xskxceiver` is the main AF_XDP packet-transfer selftest executable. It parses interface/test options, validates XDP support, initializes test specifications, runs selected packet tests across two interfaces, and cleans up attached XDP programs.

## Important APIs/data structures
- Uses `struct ifobject` and `struct test_spec` from the XSK selftest support headers.
- Global options include print-tests mode, test mode, and selected test number.
- Key functions include `parse_command_line`, `validate_interface`, `ifobj_zc_avail`, `is_xdp_supported`, `run_pkt_test`, `xsk_unload_xdp_programs`, `print_tests`, and `main`.
- Uses helper modules from the AF_XDP selftest suite for packet stream generation, namespace/interface setup, and XDP program attach.

## Control flow
`main` creates TX/RX interface objects, parses `-i` interface arguments and mode/test selectors, validates interface availability and XDP support, initializes the test matrix, optionally prints test names, then iterates over selected tests. Each test is run through the common packet-test executor and followed by XDP program unload/cleanup.

## Dependencies
The file depends on root/network privileges, valid interfaces (often a veth pair from shell harnesses), AF_XDP/XDP kernel support, libbpf helpers, `network_helpers`, and companion XSK test support code not listed here.

## Integration points
It is invoked by shell harnesses such as `xsk_prereqs.sh` and consumes the local AF_XDP helper API in `xsk.c`/`xsk.h`. It is the executable aggregation point for many AF_XDP behavioral tests.

## Risks
- Much of the behavior lives in support files outside this work item, so this file is mainly orchestration.
- Zerocopy availability is driver dependent and must be detected per interface.
- Cleanup must detach XDP programs even on failed tests to avoid contaminating later cases.

## Test/build signals
Build signal is successful creation of the `xskxceiver` binary with its support objects. Runtime signals include interface validation, optional test listing, selected tests returning kselftest status, and no leftover XDP programs on the test interfaces.
