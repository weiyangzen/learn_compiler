# Research: sources/linux/net/mptcp/syncookies.c

## Purpose

This file provides best-effort state retention for MPTCP MP_JOIN handshakes when TCP syncookies are used. MP_CAPABLE can reconstruct enough state from the ACK cookie path, but MP_JOIN lacks the token and server nonce in the final ACK, so this file stores a compact join record indexed by an skb-derived hash.

## Important APIs and Data Structures

The main local data structure is `struct join_entry`, which stores token, remote nonce, local nonce, remote/local IDs, backup flag, and a validity bit. There are 1024 static `join_entries`, each protected by a matching `join_entry_locks` spinlock.

External APIs are `subflow_init_req_cookie_join_save()`, `mptcp_token_join_cookie_init_state()`, and `mptcp_join_cookie_init()`. The hash helper `mptcp_join_entry_hash()` combines TCP sequence data, network namespace hash mix, TCP ports, and a per-boot random secret.

## Control Flow

During an MP_JOIN SYN handled through syncookies, `subflow_check_req()` in `subflow.c` validates the token and calls `subflow_init_req_cookie_join_save()`. This hashes the SYN packet and stores the MP_JOIN state into the selected slot under its spinlock.

When the cookie ACK later arrives, `mptcp_subflow_init_cookie_req()` calls `mptcp_token_join_cookie_init_state()`. That function recomputes the slot hash using ACK sequence adjustment, consumes the valid entry, looks up the MPTCP socket by token in the same namespace, and reconstructs fields in the request socket so the later MP_JOIN HMAC validation path can run.

Initialization simply sets up all slot spinlocks in `mptcp_join_cookie_init()`.

## Dependencies

The file depends on skbuff and TCP header metadata, `jhash_3words()`, `net_hash_mix()`, MPTCP request-socket structures from `protocol.h`, and `mptcp_token_get_sock()` from token management. It assumes TCP syncookie validation has already accepted the ACK before reconstruction is attempted.

## Integration Points

It is directly integrated with `subflow.c` request initialization and syncookie reconstruction. It also depends on `token.c` to turn the stored token into a live `struct mptcp_sock` reference. The returned MPTCP socket reference is placed in `subflow_req->msk` and later owned by the normal accepted-subflow flow.

## Risks

The table is intentionally small and has no timeout handling. Collisions overwrite old state, and a valid slot is consumed on first lookup even if later validation fails. This is acceptable as a syncookie fallback but means MP_JOIN under SYN flood or hash collision pressure can fail spuriously. Correct sequence adjustment in the hash is critical: SYN uses the raw sequence while ACK uses `seq - 1`. Reference ownership of the returned MPTCP socket must remain aligned with request destruction and accepted subflow handoff.

## Test and Build Signals

Build coverage comes with MPTCP syncookie-capable builds. Runtime testing should include MP_JOIN with syncookies enabled, token miss paths, saturated/colliding slot behavior, namespace isolation, and HMAC validation after reconstructed state. Useful signals are failed join counters in `subflow.c`, successful additional subflow establishment under syncookie mode, and absence of leaked MPTCP socket references.
