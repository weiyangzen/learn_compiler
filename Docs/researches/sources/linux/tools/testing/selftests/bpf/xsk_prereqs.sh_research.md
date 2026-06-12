# Research: sources/linux/tools/testing/selftests/bpf/xsk_prereqs.sh

## Purpose
This shell helper validates and prepares prerequisites for AF_XDP `xskxceiver` tests. It checks root execution, veth support, `ip` tool availability, interface cleanup, and wraps `xskxceiver` invocation/status reporting.

## Important APIs/data structures
- Kselftest status constants `ksft_pass`, `ksft_fail`, `ksft_xfail`, `ksft_xpass`, and `ksft_skip`.
- `XSKOBJ=xskxceiver` selects the binary under test.
- Functions include `validate_root_exec`, `validate_veth_support`, `validate_ip_utility`, `cleanup_iface`, `clear_configs`, `exec_xskxceiver`, and status helpers.
- Uses variables supplied by the caller such as `VETH0`, `VETH1`, `ARGS`, `busy_poll`, `list`, `TEST_NAME`, `statusList`, and `nameList`.

## Control flow
Callers source or execute this helper before running AF_XDP tests. Validation functions exit with kselftest-style status on hard prerequisites. `exec_xskxceiver` builds optional arguments, runs `./xskxceiver -i VETH0 -i VETH1`, captures the return value, and records or prints test status unless listing mode is active.

## Dependencies
The script depends on Bash, root privileges, `iproute2`, kernel veth support, and a built `xskxceiver` binary in the current directory.

## Integration points
It is part of the XSK selftest shell harness, coordinating environment setup around the C `xskxceiver` executable and kselftest result formatting.

## Risks
- Several variables are expected from the caller and are not locally initialized.
- `test_exit` exits with status `1` even for skip/fail constants after printing, so caller interpretation must match existing harness behavior.
- Interface cleanup assumes XDP mode names and MTU values passed by caller are valid.

## Test/build signals
There is no compile step. Runtime signal is prerequisite validation passing, `xskxceiver` executing against a veth pair, and status output marked PASS, FAIL, or SKIPPED.
