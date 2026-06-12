# Research: sources/linux/include/linux/stringhash.h

## Purpose
Defines non-cryptographic byte-string hashing helpers optimized for pathname components and dentry-style name lookups.

## Important APIs/data structures
`init_name_hash()`, `partial_name_hash()`, `end_name_hash()`, `full_name_hash()`, `hashlen_string()`, and `hashlen_hash()`/`hashlen_len()`/`hashlen_create()` are the exposed helpers.

## Control flow
Version 1 updates a rolling hash one byte at a time and folds it through `hash_long()`. Architectures with word-at-a-time support can provide faster full-name hashing. Hash-plus-length values pack a 32-bit hash and 32-bit length into a `u64`.

## Dependencies
Depends on compiler purity annotations, integer types, and generic hash helpers; optimized implementations depend on architecture word access support outside this header.

## Integration points
Used by VFS dcache, auth-domain hashing, and filesystem code that needs fast lookup hashes for short names.

## Risks
Hashes are explicitly unstable across versions, architectures, or boots and are not collision-resistant. Persisting them or using them for untrusted collision defense is incorrect.

## Test/build signals
Builds with and without word-at-a-time support, dcache lookup tests, filesystem casefold/name tests, and hash collision behavior under stress are relevant signals.
