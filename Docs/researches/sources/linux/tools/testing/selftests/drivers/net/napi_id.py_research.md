# Research: sources/linux/tools/testing/selftests/drivers/net/napi_id.py

## Purpose
This Python kselftest verifies that accepted TCP sockets report a nonzero incoming NAPI ID through the helper program.

## Important APIs/Data Structures
The script uses `NetDrvEpEnv` for endpoint setup, `rand_port` for an available TCP port, `bkg` for running the helper in the background, `cmd` for client traffic, and `ksft_eq` for assertions.

## Control Flow
`test_napi_id` starts `napi_id_helper` listening on the configured address and random port, sends one byte through `socat` from the remote side, exits the background context, and asserts the helper returned zero. `main` creates the environment, runs the single test, and exits through kselftest helpers.

## Dependencies
It depends on the Python selftest library `lib.py`, `socat`, the compiled `napi_id_helper`, and a network driver endpoint environment with local and remote addresses.

## Integration Points
The script pairs with `napi_id_helper.c`; the Python side manages topology and traffic while the C helper performs the socket option check.

## Risks
If `socat` is unavailable, remote command execution fails, or the helper cannot bind/listen, the test fails before checking NAPI ID. It assumes the endpoint path exercises a NAPI-backed receive path.

## Test/Build Signals
The key signal is `server.ret == 0`, meaning the helper accepted a connection and observed a nonzero `SO_INCOMING_NAPI_ID`.
