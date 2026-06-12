# Research: sources/linux/tools/testing/selftests/net/mptcp/diag.sh

## Purpose
`diag.sh` validates MPTCP diagnostic visibility through `ss`, `/proc/net/protocols`, MPTCP counters, and the `mptcp_diag` helper. It checks listener counts, established socket counts, fallback state, remote keys, in-use counters, and dump-by-token/subflow behavior.

## Important APIs/Data Structures
- `ns` is the test namespace initialized by `mptcp_lib_ns_init`.
- `ret` accumulates kselftest failure status.
- Check helpers include `chk_msk_nr`, `chk_listener_nr`, `wait_msk_nr`, `chk_msk_fallback_nr`, `chk_msk_remote_key_nr`, `chk_msk_inuse`, `chk_msk_cestab`, `chk_dump_one`, and `chk_dump_subflow`.
- `flush_pids` terminates lingering `mptcp_connect` processes via `SIGUSR1` then waits for namespace process exit.

## Control Flow
After tool and MPTCP checks, the script creates a namespace, starts MPTCP listeners/clients with `mptcp_connect`, checks diagnostic counts after handshakes, verifies fallback with a TCP listener, stress-tests many concurrent MPTCP sockets and listeners, flushes processes between phases, prints TAP results, and exits with accumulated status.

## Dependencies
It depends on `mptcp_lib.sh`, generated binaries `mptcp_connect` and `mptcp_diag`, `ip`, `ss`, MPTCP kernel support, `/proc/net/protocols`, and MPTCP counters.

## Integration Points
Built and run by the MPTCP kselftest Makefile. It exercises the C helper `mptcp_diag.c` against live sockets created by `mptcp_connect.c`.

## Risks
Diagnostic text parsing from `ss` and helper output is format-sensitive. Timing around process termination and socket establishment can flake under load. Feature probing may skip when expected kernel support is absent.

## Test/Build Signals
Each check emits a TAP result through `mptcp_lib_result_*`. Final success is `mptcp_lib_result_print_all_tap` followed by exit status 0.
