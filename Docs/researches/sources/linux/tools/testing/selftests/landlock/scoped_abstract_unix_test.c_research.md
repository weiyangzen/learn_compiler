# Research: sources/linux/tools/testing/selftests/landlock/scoped_abstract_unix_test.c

## Purpose
Tests `LANDLOCK_SCOPE_ABSTRACT_UNIX_SOCKET` for abstract UNIX stream/datagram sockets across parent, child, grandchild, inherited socket, pathname socket, datagram, and audit scenarios.

## Important APIs/Data Structures
Uses abstract `AF_UNIX` addresses in `service_fixture`, `create_scoped_domain()`, a local filesystem-domain helper for non-scope domains, `socket`, `bind`, `listen`, `connect`, `sendto`, `socketpair`, `send_fd`, `recv_fd`, and audit matching.

## Control Flow
The `scoped_domains` fixture validates parent-to-child and child-to-parent connect permission using shared domain variants. `scoped_audit` checks denied datagram connection logging. `scoped_vs_unscoped` builds a three-process tree and applies scoped or other domains at each level. Further tests cover sockets created outside a domain, pathname versus abstract sockets, connected datagram behavior after scoping, and self-connect denial through inherited sockets.

## Dependencies
Depends on `common.h`, `audit.h`, `scoped_common.h`, `scoped_base_variants.h`, and `scoped_multiple_domain_variants.h`.

## Integration Points
It is the main consumer of the scoped-domain variant headers for abstract UNIX socket policy and also verifies Landlock audit formatting for abstract socket paths.

## Risks
Pipe synchronization and multi-process ordering are essential; missed synchronization could make errors look like policy failures. UNIX socket semantics differ between stream, datagram, connected, non-connected, pathname, abstract, and unnamed sockets.

## Test/Build Signals
Passing tests show `EPERM` only for cross-domain abstract socket actions, pathname and unnamed socket traffic remaining unaffected, and expected audit records for denied abstract socket access.
