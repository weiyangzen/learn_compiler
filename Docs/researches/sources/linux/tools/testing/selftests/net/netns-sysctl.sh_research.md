# Research: sources/linux/tools/testing/selftests/net/netns-sysctl.sh

## Purpose
This shell selftest checks that network buffer sysctls under `net.core` are visible in network namespaces but remain read-only there. It protects expected ownership of core memory defaults by the initial network namespace.

## Important APIs/Data Structures
The script iterates over `rmem_default`, `rmem_max`, `wmem_default`, and `wmem_max`. It uses `setup_ns test_ns`, host `/proc/sys/net/core/*` writability checks, host `sysctl -w`, and namespace `sysctl -n` reads.

## Control Flow
For each sysctl, it verifies the file is writable in the initial namespace, writes `300000`, checks that the test namespace reads the same value, then verifies the file is not writable from inside the namespace. Any mismatch calls `fail()` and exits.

## Dependencies
It sources `lib.sh` and requires `ip netns`, `sysctl`, `/proc/sys`, and enough privilege to write host net core sysctls.

## Integration Points
This is a focused networking core namespace isolation test. It uses a single temporary namespace and relies on host-owned sysctls being projected read-only into child netns.

## Risks
The script changes host sysctl values and does not save/restore their prior values. It should run in an isolated selftest environment. Permission restrictions or read-only `/proc/sys` mounts will cause failures unrelated to kernel semantics.

## Test/Build Signals
Success prints `Test passed OK`. Any failure prints `ERROR:` with the affected sysctl and exits nonzero.
