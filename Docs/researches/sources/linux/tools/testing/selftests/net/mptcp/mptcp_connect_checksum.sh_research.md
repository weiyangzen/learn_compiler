# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect_checksum.sh

## Purpose
This wrapper runs the main MPTCP connectivity harness with MPTCP data checksum testing enabled.

## Important APIs/Data Structures
- `MPTCP_LIB_KSFT_TEST` is set to the wrapper basename so shared reporting identifies this subtest.
- It delegates to `mptcp_connect.sh` with `-C` and forwards all caller arguments.

## Control Flow
The script computes its directory, sets the environment variable for the child invocation, and `exec`-style runs `mptcp_connect.sh -C "$@"` as a normal command.

## Dependencies
It depends on sibling `mptcp_connect.sh`, `mptcp_lib.sh` through that script, and kernel support for `net.mptcp.checksum_enabled`.

## Integration Points
Listed in `mptcp/Makefile` as a standalone kselftest program. It reuses all topology and transfer logic from `mptcp_connect.sh`.

## Risks
Any checksum-specific failure is reported by the delegated script. The wrapper has no independent skip logic; unsupported checksum behavior must be handled downstream.

## Test/Build Signals
A successful run is exactly a successful `mptcp_connect.sh -C` run with TAP names associated with `mptcp_connect_checksum`.
