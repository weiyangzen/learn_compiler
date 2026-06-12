# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_concat_range.sh

## Purpose
`nft_concat_range.sh` is a comprehensive nftables set test for concatenated ranged fields. It covers correctness, large-set representation, concurrent mutation, element timeouts, performance baselines, and regressions for previously reported bugs.

## Important APIs/Data Structures
The file defines many `TYPE_*` descriptors with display text, nft set type specs, rule match specs, source/destination field formatters, counts, protocols, race parameters, and performance settings. It uses a shared `set_template` for `inet filter` correctness and `netdev perf` performance tables. Helper functions format IPv4/IPv6/MAC/port/proto fields, add/delete elements, send packets, check counters, and run pktgen-based performance injections.

## Control Flow
The script re-execs under `unshare -n`, creates a temporary file, and iterates `TESTS` over all `TYPES` or `BUGS`. For each descriptor it evals the descriptor fields and runs the selected test function. Correctness tests add ranges and verify matching/nonmatching traffic; concurrency tests mutate sets from one worker per CPU while flooding traffic; timeout tests wait for expiry; reported-issue tests replay focused regression scenarios.

## Dependencies
It requires root, `nft`, `ip`, veth namespaces, packet generators such as `sendip`, `socat`, `nc`, `iperf3`, or `ping` depending on descriptor, and optional pktgen scripts for performance mode.

## Integration Points
The test stresses nftables pipapo/ranged concatenation internals through user-visible nft set operations and packet matching. `nft_concat_range_perf.sh` selects only the performance group.

## Risks
The script relies heavily on `eval` of in-file descriptors and generated shell functions. Some tests are slow, race-oriented, or dependent on optional packet tools; slow machines alter timeout/round counts. Exact counter checks can expose both kernel bugs and traffic generation failures.

## Test/Build Signals
Each test/subtest prints a `TEST:` heading and pass/fail information through buffered diagnostics. Failures dump relevant nft rulesets or element state; skips use kselftest skip codes when prerequisites are missing.
