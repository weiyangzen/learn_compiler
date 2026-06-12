# Research: sources/linux/tools/testing/selftests/net/hsr/link_faults.sh

## Purpose
Stress-tests HSRv0, HSRv1, and PRP behavior under link faults, packet loss, high packet loss, and packet reordering. It verifies no packet loss and bounded duplicates during a 400-packet ping run.

## Important APIs/data structures
Key functions are `setup_hsr_topo`, `setup_prp_topo`, `wait_for_hsr_node_table`, `setup_topo`, `check_ping`, `test_clean`, `test_cut_link`, `test_packet_loss`, and `test_reordering`. It uses namespaces `node1..node3` or `node1..node2`, HSR/PRP devices, veth LAN A/B links, and `tc netem` qdiscs.

## Control flow
`tests_run` executes all protocol/scenario combinations listed in `ALL_TESTS`. Each test creates a fresh topology, optionally modifies a link or qdisc, runs `check_ping`, logs the result, and relies on the exit trap to clean namespaces.

## Dependencies
The script sources `../lib.sh` and uses `ip`, `tc netem`, `ping`, debugfs HSR node tables, and kselftest logging helpers.

## Integration points
It integrates HSR/PRP redundancy with Linux traffic control fault injection, providing recovery coverage beyond simple connectivity.

## Risks
Timing and probabilistic netem behavior can be flaky. `check_ping` parses ping summary text for duplicates and packet loss. Debugfs node table access is required for HSR setup validation.

## Test/build signals
Pass signals are `0%` packet loss and duplicates no greater than the accepted threshold for each scenario, with `log_test` entries for all HSRv0, HSRv1, and PRP cases.
