# Research: sources/linux/security/apparmor/include/af_unix.h

## Purpose

`include/af_unix.h` declares AppArmor's Unix domain socket mediation interface and small helper macros for identifying Unix socket address forms and connection state.

## Important APIs and Data Structures

- Address macros include `unix_addr()`, `unix_addr_len()`, `is_unix_addr_abstract_name()`, `is_unix_addr_anon()`, and `is_unix_addr_fs()`.
- Socket-state macros include `unix_peer()`, `is_unix_anonymous()`, `is_unix_fs()`, and `is_unix_connected()`.
- Public prototypes cover socket creation, bind, connect, listen, accept, message, option, peer, and file permission checks.
- `aa_sunaddr()` returns a Unix socket address and length from a `struct unix_sock`.

## Control Flow

The header has no executable control flow. It defines predicates used by `af_unix.c` and callers to route filesystem-backed sockets to path mediation and abstract/anonymous sockets to network policy checks.

## Dependencies

It depends on `<net/af_unix.h>` for `struct unix_sock`, `struct sockaddr_un`, and Unix socket internals, plus AppArmor labels from `label.h`.

## Integration Points

The prototypes are consumed by AppArmor LSM socket/file code. `file.c` uses `aa_unix_file_perm()` when open files are Unix sockets, and socket hooks use the other entry points implemented in `af_unix.c`.

## Risks

The macros rely on kernel Unix socket internals such as `unix_sk(sk)->addr`, `addr->name->sun_path`, and socket state. Address-length checks must match AF_UNIX ABI expectations; misuse before socket setup or during teardown can see null socket internals.

## Test and Build Signals

Signals include clean compilation of all AppArmor AF_UNIX users, correct classification of pathname, abstract, anonymous, and connected sockets, and no null dereferences during socket creation/teardown paths.
