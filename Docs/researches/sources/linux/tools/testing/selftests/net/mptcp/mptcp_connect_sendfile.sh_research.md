# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect_sendfile.sh

## Purpose
This wrapper runs the main MPTCP connectivity harness using the sendfile-based data-copy mode in `mptcp_connect`.

## Important APIs/Data Structures
- `MPTCP_LIB_KSFT_TEST` identifies this wrapper's kselftest name.
- It delegates to `mptcp_connect.sh` with `-m sendfile`.

## Control Flow
The script invokes the sibling harness with sendfile mode and forwards all original arguments.

## Dependencies
It depends on `mptcp_connect.sh` and a generated `mptcp_connect` binary with sendfile support.

## Integration Points
Listed in `mptcp/Makefile` as a standalone test program to report sendfile transfer coverage separately from default poll mode.

## Risks
No independent setup or validation exists here; all risks are inherited from the shared harness plus sendfile-specific kernel/helper behavior.

## Test/Build Signals
Success is a zero-exit TAP run from `mptcp_connect.sh -m sendfile`.
