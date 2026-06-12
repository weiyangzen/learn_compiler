# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect_splice.sh

## Purpose
This wrapper runs the main MPTCP connectivity harness using the splice-based data-copy mode in `mptcp_connect`.

## Important APIs/Data Structures
- `MPTCP_LIB_KSFT_TEST` sets reporting context to the wrapper basename.
- It delegates to `mptcp_connect.sh` with `-m splice`.

## Control Flow
The wrapper resolves the sibling harness path and invokes it with splice mode plus forwarded caller arguments.

## Dependencies
It depends on `mptcp_connect.sh` and a generated `mptcp_connect` binary with splice support.

## Integration Points
Listed in `mptcp/Makefile` to provide independent kselftest coverage for splice-based MPTCP transfers.

## Risks
The wrapper has no local skip or cleanup handling. Failures are inherited from the shared topology and splice code path.

## Test/Build Signals
Success is a zero-exit TAP run from `mptcp_connect.sh -m splice`.
