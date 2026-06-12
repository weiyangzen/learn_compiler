# Research: sources/linux/include/linux/dns_resolver.h

## Purpose
This header declares the in-kernel DNS resolver upcall API used by network filesystems such as CIFS DFS and AFS.

## Important APIs/data structures
- `dns_query()` performs a DNS lookup within a `struct net` namespace for a record type and name, with optional query options, result output, expiry output, and cache invalidation control.

## Control flow
Callers pass namespace, record type, name and length, options, result and expiry pointers, and an `invalidate` flag. The resolver implementation performs or requests name resolution and returns allocated result data through `_result` plus cache lifetime through `_expiry`.

## Dependencies
The file includes `uapi/linux/dns_resolver.h`, forward-declares `struct net`, and uses `time64_t`, `size_t`, and `bool`.

## Integration points
It integrates filesystem/client code with the keyring/upcall-backed DNS resolver implementation, allowing kernel subsystems to resolve host names or special records without embedding DNS protocol logic.

## Risks
Callers must manage returned result memory according to the implementation contract and must pass correct name lengths. Upcall failure, namespace mismatch, stale cache entries, or unintended invalidation can break mount or referral flows.

## Test/build signals
Build success requires the resolver implementation when callers link against `dns_query()`. Runtime signals include successful DFS/AFS resolution, correct expiry propagation, and predictable behavior when `invalidate` is true.
