# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_connect_mmap.sh

## Purpose
This wrapper runs the main MPTCP connectivity harness using the mmap-based data-copy mode in `mptcp_connect`.

## Important APIs/Data Structures
- `MPTCP_LIB_KSFT_TEST` is set to the wrapper basename.
- It delegates to `mptcp_connect.sh` with `-m mmap`.

## Control Flow
The wrapper resolves its directory and invokes the shared harness with mmap mode plus all forwarded arguments.

## Dependencies
It depends on sibling `mptcp_connect.sh` and the generated `mptcp_connect` binary supporting `-m mmap`.

## Integration Points
Listed in `mptcp/Makefile` as a separate kselftest so mmap I/O gets independent reporting while sharing the same network scenarios.

## Risks
The wrapper does not add logic beyond mode selection. Failures may stem from mmap transfer handling in `mptcp_connect.c` or from the shared harness topology.

## Test/Build Signals
Success is a zero-exit TAP run from `mptcp_connect.sh -m mmap`.
