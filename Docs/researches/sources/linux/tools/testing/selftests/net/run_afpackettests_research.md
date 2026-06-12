# Research: sources/linux/tools/testing/selftests/net/run_afpackettests

## Purpose
`run_afpackettests` is a small shell runner for AF_PACKET selftest binaries. It executes packet socket fanout, tpacket, and tx-ring overwrite tests in isolated network namespaces where appropriate.

## Important APIs and Data Structures
The runner uses `ksft_skip=4` and a cumulative `ret` flag. It invokes `./in_netns.sh ./psock_fanout`, `./in_netns.sh ./psock_tpacket`, and `./in_netns.sh ./txring_overwrite`. `/proc/kallsyms` is used as a capability signal before `psock_tpacket`.

## Control Flow
The script exits with kselftest skip code when not run as root. It prints a banner for each subtest, runs the binary, and maps each exit status to `[PASS]` or `[FAIL]`. `psock_tpacket` is skipped when `/proc/kallsyms` is absent. The final process exit is `0` if all run subtests pass, otherwise `1`.

## Dependencies
It depends on root privileges, `in_netns.sh`, the local AF_PACKET test binaries, shell utilities, and kernel support for packet sockets and the tested ring/fanout features.

## Integration Points
This file is a kselftest wrapper, not a test binary. It integrates multiple compiled AF_PACKET tests into a single target and relies on `in_netns.sh` to reduce interference with host networking.

## Risks
The variable `msg` is referenced in the root error path but is not set locally, so the message may be blank. The runner assumes binaries exist in the current directory and that namespace setup works. `/proc/kallsyms` is a coarse proxy for `psock_tpacket` prerequisites.

## Test/Build Signals
Output banners followed by `[PASS]`, `[FAIL]`, or `[SKIP] CONFIG_KALLSYMS not enabled` are the main signals. Missing binaries, non-root execution, or namespace failures cause nonzero or skip exits.
