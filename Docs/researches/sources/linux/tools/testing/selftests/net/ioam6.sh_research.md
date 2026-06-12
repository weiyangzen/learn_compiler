# Research: sources/linux/tools/testing/selftests/net/ioam6.sh

## Purpose
This script validates IPv6 IOAM local configuration, encapsulating-node output behavior, and transit-node input behavior. It creates Alpha, Beta, and Gamma namespaces, configures IOAM namespace/schema/sysctl state, injects IOAM routes, sends IPv6 pings, and verifies packets with `ioam6_parser`.

## Important APIs and Data Structures
The `ALPHA` and `BETA` arrays mirror the parser's expected IOAM node data. `TESTS_LOCAL`, `TESTS_OUTPUT`, and `TESTS_INPUT` enumerate handlers. `bit2type` and `bit2size` map IOAM trace type bits to expected trace sizes. Key helpers are `check_kernel_compatibility()`, `setup()`, `cleanup()`, `run_test()`, `run()`, and log helpers.

## Control Flow
The script checks root and `ip`, probes route support for `encap ioam6`, optionally loads `ip6_tunnel`, creates the three-node topology, configures IOAM IDs, namespaces, schema, forwarding, and reachability, then runs local tests in global, inline, and encap modes. It next runs output tests with Beta IOAM disabled, then input tests with Beta IOAM enabled. Output and input handlers mutate Alpha's route to add a specific IOAM preallocated trace, start `ioam6_parser` on Gamma, send one ping, wait for parser validation, and restore the route.

## Dependencies
It depends on `lib.sh`, iproute2 IOAM route and namespace commands, IPv6 forwarding, ping6, optional `ip6_tunnel`, root privileges, and the compiled `ioam6_parser` binary.

## Integration Points
The script and `ioam6_parser.c` are tightly coupled: namespace data, schema text, trace type names, trace sizes, and source/destination expectations must remain synchronized.

## Risks
This is a large matrix with many mutable route and sysctl transitions; a failed cleanup can contaminate later tests. Encap tests are skipped when tunnel support is unavailable. Small timing windows exist around starting the packet parser before sending the ping.

## Test/Build Signals
Skip signals are emitted for missing privileges, missing `ip`, failed topology setup, missing IOAM route support, or absent tunnel support for encap-only cases. Per-test output uses `[ OK ]`, `[SKIP]`, and `[FAIL]`; any failure exits with `ksft_fail`, otherwise `ksft_pass`.
