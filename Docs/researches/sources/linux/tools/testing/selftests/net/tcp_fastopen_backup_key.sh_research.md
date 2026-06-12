# Research: sources/linux/tools/testing/selftests/net/tcp_fastopen_backup_key.sh

## Purpose
This shell wrapper runs the TCP Fast Open backup-key C test in an isolated network namespace for IPv4, IPv6, procfs key mode, sockopt key mode, and rotating backup-key mode. It verifies that no passive TFO cookie failures are recorded.

## Important APIs/Data Structures
- `NETNS` is a unique temporary namespace name.
- `setup()` creates the namespace, brings up loopback, and enables `net.ipv4.tcp_fastopen=3`.
- `cleanup()` deletes the namespace on exit.
- `do_test()` flushes TCP metrics, runs `./tcp_fastopen_backup_key` with one option string, reads `TcpExtTCPFastOpenPassiveFail` through `nstat`, and fails if it is nonzero.

## Control Flow
The script enables `set -e`, creates the namespace, and sequentially runs sixteen cases: IPv4 and IPv6 repeated for default procfs mode, sockopt mode, rotating mode, and sockopt plus rotating mode. Each case flushes route/TCP metrics first so stale cookies do not affect the next run.

## Dependencies
Runtime dependencies include `ip netns`, loopback, sysctl write access, `nstat`, the compiled `tcp_fastopen_backup_key` binary in the current directory, and TCP Fast Open kernel support.

## Integration Points
This script supplies environment and counter validation for `tcp_fastopen_backup_key.c`. It is expected to be invoked by the net selftests Makefile or test runner from a directory containing the compiled binary.

## Risks
The script assumes `nstat -az` emits `TcpExtTCPFastOpenPassiveFail` and that `awk '{print $2}'` returns a scalar value. Namespace deletion in `cleanup()` is unconditional and can print errors if setup fails before namespace creation. Stale metrics are explicitly flushed because they can otherwise produce false failures.

## Test/Build Signals
There is no build logic in this script. Passing output ends with `all tests done`; any nonzero passive-fail counter or binary failure aborts the script because of `set -e`.
