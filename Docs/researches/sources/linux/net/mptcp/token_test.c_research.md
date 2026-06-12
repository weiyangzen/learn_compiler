# Research: sources/linux/net/mptcp/token_test.c

## Purpose

This file is a KUnit suite for MPTCP token management. It constructs minimal request sockets, subflow contexts, and MPTCP sockets in memory, then verifies core token lifecycle behavior without requiring full network traffic.

## Important APIs and Data Structures

The suite uses KUnit helpers and minimal allocations of `struct mptcp_subflow_request_sock`, `struct inet_connection_sock`, `struct mptcp_subflow_context`, and `struct mptcp_sock`. Helper builders initialize request token state, attach sockets to `init_net`, set basic MPTCP socket refcounts, and provide enough protocol fields for token helpers to dereference `sk_prot`.

The test cases are `mptcp_token_test_req_basic`, `mptcp_token_test_msk_basic`, `mptcp_token_test_accept`, and `mptcp_token_test_destroyed`.

## Control Flow

`mptcp_token_test_req_basic()` creates a request token and confirms it is nonzero but not visible through established-socket lookup, then destroys the request token. `mptcp_token_test_msk_basic()` wires an inet connection socket ULP context to a minimal MPTCP socket, calls `mptcp_token_new_connect()`, checks token propagation to the MPTCP socket, verifies lookup and refcounting, then destroys the token.

`mptcp_token_test_accept()` creates a request token, migrates it to an MPTCP socket via `mptcp_token_accept()`, confirms request destruction becomes a no-op for the moved token, and cleans up the socket token. `mptcp_token_test_destroyed()` simulates a race by setting the socket refcount to zero before lookup and expects `mptcp_token_get_sock()` to reject the socket.

## Dependencies

The file depends on KUnit, MPTCP protocol definitions, `init_net`, `tcp_prot`, and the token helpers exported for KUnit module builds. It intentionally builds lightweight fake objects rather than real TCP sockets.

## Integration Points

This test suite validates behavior implemented in `token.c`. It indirectly constrains subflow join behavior because MP_JOIN depends on `mptcp_token_get_sock()` returning a live MPTCP socket reference and not exposing pending request entries as established sockets.

## Risks

The fake socket objects only initialize fields needed by current token code. If token management starts using additional socket fields, tests may fail for fixture reasons or miss real integration behavior. The suite exercises happy paths and one destroyed-refcount race, but it does not stress duplicate-token retries, hash bucket chain limits, namespace mismatch, iterator behavior, or concurrent destroy/lookup interleavings.

## Test and Build Signals

The suite is registered as `mptcp-token` through `kunit_test_suite()`. Useful build signals are successful KUnit compilation with the relevant MPTCP KUnit configuration and exported helper symbols. Runtime pass signals are all four KUnit cases succeeding and no WARN splats from token accept/destroy verification.
