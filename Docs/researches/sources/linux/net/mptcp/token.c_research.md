# Research: sources/linux/net/mptcp/token.c

## Purpose

This file manages MPTCP connection tokens. Tokens identify MPTCP connections during MP_JOIN and provide lookup from a peer-supplied 32-bit token to either a pending request socket or a fully established MPTCP socket. It also generates local keys and initial data sequence numbers for active and passive MP_CAPABLE handshakes.

## Important APIs and Data Structures

The hash table is an array of `struct token_bucket`, each with a spinlock, aggregate `chain_len`, a nulls hlist for request sockets, and a nulls hlist for established MPTCP sockets. `TOKEN_MAX_CHAIN_LEN` limits each bucket to four entries, reducing lookup and collision exposure.

Important APIs are `mptcp_token_new_request()`, `mptcp_token_new_connect()`, `mptcp_token_accept()`, `mptcp_token_exists()`, `mptcp_token_get_sock()`, `mptcp_token_iter_next()`, `mptcp_token_destroy_request()`, `mptcp_token_destroy()`, and `mptcp_token_init()`. KUnit builds may export additional helpers for tests.

## Control Flow

Passive MP_CAPABLE requests call `mptcp_token_new_request()` after choosing a local key. It derives token and IDSN, checks the bucket for zero token, overlong chain, or duplicate token, then inserts the request. Active connects use `mptcp_token_new_connect()`, generating random keys until a unique token is inserted into the established-socket chain.

When a passive connection is accepted, `mptcp_token_accept()` removes the request entry and inserts the cloned MPTCP socket without reducing `chain_len`, because the bucket occupancy remains one token. MP_JOIN lookup uses `mptcp_token_get_sock()`, which walks under RCU, checks namespace equality, increments the socket refcount only if nonzero, and revalidates after the refcount increment.

Destroy paths remove the request or established socket under the bucket lock and decrement `chain_len`. Initialization allocates a large system hash and initializes nulls heads and locks.

## Dependencies

The file depends on MPTCP crypto helpers for key-to-token/IDSN derivation, Linux random bytes, socket refcounting, nulls hlist RCU traversal, per-network namespace checks, and TCP/MPTCP socket structures from `protocol.h`.

## Integration Points

`subflow.c` uses this file for passive MP_CAPABLE request creation, active MP_CAPABLE setup, MP_JOIN token lookup, accept-time request-to-socket migration, and request/socket teardown. `syncookies.c` also relies on `mptcp_token_get_sock()` when reconstructing MP_JOIN cookie state. Diagnostic or proc-style iteration can use `mptcp_token_iter_next()`.

## Risks

Token uniqueness is probabilistic and bounded by retry counts. A busy bucket returns `-EBUSY`, causing fallback or connection failure depending on caller context. The RCU lookup and refcount revalidation are subtle; changing ordering can return a socket after token reuse or namespace mismatch. `mptcp_token_accept()` intentionally does not decrement `chain_len` while replacing a request with a socket, so destroy paths must be the only occupancy decrement after acceptance.

## Test and Build Signals

KUnit coverage is provided by `token_test.c` for basic request insertion, active socket insertion, accept migration, and destroyed-refcount lookup behavior. Additional build/runtime signals should cover hash initialization, duplicate token pressure, namespace-scoped lookup, iterator behavior, and MPTCP join selftests that exercise token lookup under concurrent connect/close.
