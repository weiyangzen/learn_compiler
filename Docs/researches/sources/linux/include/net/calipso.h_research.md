# Research: sources/linux/include/net/calipso.h

## Purpose

This header declares CALIPSO IPv6 security-label support. It defines DOI metadata, cache tunables, and initialization/validation hooks for the Common Architecture Label IPv6 Security Option implementation.

## Important APIs/data structures

- `CALIPSO_DOI_UNKNOWN` identifies an unknown DOI value.
- `CALIPSO_MAP_UNKNOWN` and `CALIPSO_MAP_PASS` define DOI mapping types.
- `struct calipso_doi` stores a DOI, mapping type, refcount, list linkage, and RCU head for deferred destruction.
- `calipso_cache_enabled` and `calipso_cache_bucketsize` are external sysctl-backed cache controls.
- Under `CONFIG_NETLABEL`, `calipso_init()`, `calipso_exit()`, and `calipso_validate()` provide real initialization, teardown, and option validation.
- Without `CONFIG_NETLABEL`, the inline stubs make initialization succeed, teardown a no-op, and validation accept options.

## Control flow

Network label initialization calls `calipso_init()` when CALIPSO support is enabled and later calls `calipso_exit()` during teardown. Receive or option-processing paths call `calipso_validate()` with an skb and option pointer to verify a CALIPSO IPv6 option. DOI entries are reference-counted and RCU-freed through `struct calipso_doi` state managed elsewhere.

## Dependencies

The header includes type, RCU, list, net, skb, netlabel, request socket, refcount, and unaligned-access helpers. Real behavior is gated by `CONFIG_NETLABEL`; otherwise the public functions are inline stubs.

## Integration points

CALIPSO integrates with NetLabel policy and IPv6 option validation. Sysctl code controls caching through the exported cache variables. Request socket and skb includes indicate use along network receive/connection paths that need security labeling decisions.

## Risks

The disabled `CONFIG_NETLABEL` validation stub returns true, so security-sensitive callers must understand that CALIPSO enforcement is absent in that build. DOI lifetime combines refcounting, global lists, and RCU, making reference ownership important. Option parsing must guard against malformed IPv6 option lengths and unaligned access.

## Test/build signals

Builds should cover `CONFIG_NETLABEL=y` and disabled configurations. Functional tests should validate CALIPSO option acceptance/rejection, DOI add/remove lifetime, cache enabled/disabled behavior, sysctl bucket sizing, and the permissive stub behavior when NetLabel is not built.
