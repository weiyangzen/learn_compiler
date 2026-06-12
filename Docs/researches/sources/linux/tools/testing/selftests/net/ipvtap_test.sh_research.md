# Research: sources/linux/tools/testing/selftests/net/ipvtap_test.sh

## Purpose
This selftest stresses `ipvtap` address handling by creating many ipvlan/ipvtap namespaces that concurrently add and delete random IPv4 and IPv6 addresses, then checking that no duplicate addresses remain.

## Important APIs and Data Structures
`ALL_TESTS` contains `test_ip_set`. Constants define host/physical veth names, namespace count (`32`), address churn iterations (`1024`), and timeout. `ns_run()` runs commands either globally or inside a namespace. `test_ip_set_thread()` performs random address add/delete churn on `ipvlan0`.

## Control Flow
The main path sources `lib.sh`, handles debug/test selection, and either runs the thread worker or `tests_run`. `test_ip_set()` installs cleanup, creates a host namespace, physical peer namespace, and 32 ipvtap namespaces, starts one churn worker per namespace under `timeout`, waits for all workers, gathers `ip a` output from each `ipvlan0`, and fails if any CIDR appears in more than one namespace.

## Dependencies
It depends on bash associative arrays, `lib.sh`, iproute2 support for `type ipvtap mode l2 bridge`, `timeout`, root privileges, and random shell state.

## Integration Points
The test uses the shared networking test runner functions from `lib.sh`. It targets kernel ipvtap/ipvlan address conflict handling under concurrent namespace operations.

## Risks
The test is randomized and concurrency-heavy, so failures can be timing-dependent. It suppresses most command output, which keeps logs short but can hide the exact add/delete failure path. Namespace count and iterations may be expensive on constrained systems.

## Test/Build Signals
No build step exists. Success is logged through `log_test "test multithreaded ip set"` and zero exit; duplicate final addresses or setup failure return `ksft_fail`.
