# Research: sources/linux/tools/testing/selftests/net/mptcp/simult_flows.sh

## Purpose

`simult_flows.sh` tests MPTCP scheduling and throughput behavior when simultaneous subflows have balanced or unbalanced bandwidth and delay. It builds a three-namespace routed topology, creates one additional subflow path, applies `tc netem` shaping, transfers large and small files in both directions, and verifies integrity within calculated maximum transfer times.

## Important APIs and Data Structures

- Options: `-b` bails after first error, `-c` captures packets with tcpdump, `-d` enables shell tracing, and `-i` uses `ip mptcp`.
- Topology state: `ns1` is the connector, `ns3` is the listener, and `ns2` routes between them over two shaped `ns1`-to-`ns2` links and one `ns2`-to-`ns3` link.
- Test files: `small` is about 80 KiB; `large` is about 16 MiB.
- `run_test()` sets netem rate/delay on both directions of the two paths, calculates a transfer deadline based on aggregate bandwidth plus slack, and runs forward and reverse transfers.
- `do_transfer()` launches `mptcp_connect` on both sides, waits for completion/timeout, compares both data directions, and reports diagnostics.

## Control Flow

After feature and tool checks, `setup()` creates temporary files, initializes namespaces, links veth devices, configures IPv4/IPv6 addresses and routes, enables forwarding in `ns2`, adds one subflow endpoint on `ns1`, sets PM limits, and increases timing slack for debug kernels detected through `/proc/kallsyms`.

The main body runs five scenarios: balanced bandwidth, balanced bandwidth with unbalanced delay, unbalanced bandwidth marked flaky, unbalanced bandwidth with unbalanced delay, and unbalanced bandwidth with opposed delay. Each scenario runs two transfers: small client to large server direction and the reverse. Success requires both processes to exit cleanly, no timeout, and both output files to match their inputs.

## Dependencies

- Sources `mptcp_lib.sh`.
- Requires MPTCP, `ip`, `tc`, `mptcp_connect`, and PM control via library wrappers.
- Optional packet capture uses `tcpdump`.
- Uses `nstat`, `cmp`, `dd`, and namespace-local sysctls.

## Integration Points

This is a performance-oriented selftest entry point that complements functional MP_JOIN tests. It uses the same PM wrapper layer as the other scripts but focuses on scheduler behavior under shaped links rather than exact PM event counts. It emits TAP through `mptcp_lib_result_code()`.

## Risks

- Timing thresholds are calculated heuristically from file size, bandwidth, header overhead, and a slack constant; slow CI or debug kernels may still fail.
- The unbalanced bandwidth baseline is explicitly marked flaky.
- Packet capture adds overhead and extra files, which can perturb timing.
- The test assumes netem can enforce low queue limits consistently enough for RTT/scheduler behavior.

## Test and Build Signals

Each direction of each scenario records a TAP result. Failures print process exit codes, socket/nstat diagnostics, file sizes, and packet-capture output if enabled. The script exits with `KSFT_FAIL` on non-flaky failures or `KSFT_PASS` if all selected behavior is acceptable.
