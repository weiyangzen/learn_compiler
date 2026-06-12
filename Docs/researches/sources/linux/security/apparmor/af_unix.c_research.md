# Research: sources/linux/security/apparmor/af_unix.c

## Purpose

`af_unix.c` implements fine-grained AppArmor mediation for Unix domain sockets. It checks creation, bind, listen, accept, socket options, peer communication, and file-backed socket revalidation, bridging socket policy with filesystem path mediation for pathname sockets.

## Important APIs and Data Structures

- Public entry points include `aa_unix_create_perm()`, `aa_unix_sock_perm()`, `aa_unix_bind_perm()`, `aa_unix_listen_perm()`, `aa_unix_accept_perm()`, `aa_unix_opt_perm()`, `aa_unix_peer_perm()`, and `aa_unix_file_perm()`.
- Address helpers include `aa_sunaddr()`, `match_addr()`, `match_to_local()`, `match_to_sk()`, `match_to_cmd()`, and `match_to_peer()`.
- Special address tokens model abstract, anonymous, disconnected, shutdown, and filesystem socket addresses.
- Profile-level checks include `profile_create_perm()`, `profile_sk_perm()`, `profile_bind_perm()`, `profile_listen_perm()`, `profile_accept_perm()`, `profile_opt_perm()`, and `profile_peer_perm()`.
- Socket label cache maintenance is handled by `update_sk_ctx()` and `update_peer_ctx()`.

## Control Flow

Public LSM-facing functions acquire the current label, build audit data, and iterate confined profiles. New v9 network rules use DFA protocol/address/command/peer-label matching; older policy falls back to generic address-family socket checks. Filesystem-bound sockets are mediated through `aa_path_perm()` on the socket path rather than pure network matching. Peer operations compare both local and peer labels, and `aa_unix_file_perm()` revalidates cached file/socket permissions when labels or peer state change.

## Dependencies

The file depends on Unix socket internals from `<net/af_unix.h>`, socket locking/state, AppArmor audit, label, policy, path, file, credential, and network permission helpers. It also relies on RCU label access and per-socket `aa_sk_ctx`.

## Integration Points

It is called from AppArmor LSM socket hooks and from `file.c` when an open file is a PF_UNIX socket. Filesystem socket paths integrate with normal AppArmor file rules, while abstract/anonymous sockets use network DFA policy. It updates socket contexts used by later file and peer permission checks.

## Risks

Correct locking is critical: peer lookups require Unix socket locks or state locks, while label caches use RCU and spinlocks. Filesystem socket handling must avoid using namespace-invalid `sun_path` strings and instead use `struct path`. Cache updates must not grant stale peer permissions after label changes. Address length validation prevents malformed sockaddr use.

## Test and Build Signals

Signals include successful AppArmor builds with `af_unix.o`, policy tests for abstract and pathname sockets, bind/listen/accept/send checks, peer label enforcement, socket option mediation, and correct behavior after profile replacement or socket transfer. Lockdep/KCSAN are useful for cache and socket-locking paths.
