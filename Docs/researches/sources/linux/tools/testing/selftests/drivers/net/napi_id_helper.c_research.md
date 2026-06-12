# Research: sources/linux/tools/testing/selftests/drivers/net/napi_id_helper.c

## Purpose
This C helper listens for a TCP connection, reads `SO_INCOMING_NAPI_ID` from the accepted socket, and fails if the ID is zero. It supports the `napi_id.py` selftest.

## Important APIs/Data Structures
It uses `getaddrinfo`, `socket`, `setsockopt(SO_REUSEADDR)`, `bind`, `listen`, `accept`, `getsockopt(SO_INCOMING_NAPI_ID)`, and kselftest synchronization helpers `ksft_ready` and `ksft_wait`.

## Control Flow
The program resolves address and port arguments, creates a TCP listening socket, binds and listens, announces readiness, accepts one client, reads the incoming NAPI ID socket option, drains data, waits for the harness, and returns failure if the ID is zero.

## Dependencies
It depends on libc networking headers, Linux `SO_INCOMING_NAPI_ID`, and `../../net/lib/ksft.h`.

## Integration Points
`napi_id.py` launches this helper and drives the client connection. The helper's exit status becomes the Python test assertion.

## Risks
The code assumes valid `argv[1]` and `argv[2]` and does not check `argc`. It returns `-1` for unsupported address family socket creation, which the harness treats as nonzero failure.

## Test/Build Signals
Build success requires the selftest Makefile to compile the helper. Runtime success is exit code zero after a nonzero NAPI ID is observed.
