# Research: sources/linux/security/selinux/ss/context.c

## Purpose

This file implements hashing for SELinux security contexts. It supports both valid structured contexts and invalid/unmapped string contexts.

## Important APIs/Data Structures

- `context_compute_hash()` is the only function and returns a `u32` hash.
- It operates on `struct context` fields: `user`, `role`, `type`, MLS range, and optional invalid-context string `str`/`len`.

## Control Flow

If `c->len` is nonzero, the context is treated as an invalid/unmapped string representation and hashed with `full_name_hash()`. Otherwise the function hashes user/role/type with `jhash_3words()` and then mixes in the MLS range with `mls_range_hash()`.

## Dependencies

The file depends on `linux/jhash.h`, `context.h`, and `mls.h`. It assumes `context_equal()` uses the same distinction between string-backed invalid contexts and structured valid contexts.

## Integration Points

Context hashes are used by SID table or policy structures that need efficient context lookup/comparison. The MLS range hash links context hashing to extensible bitmap hashing for categories.

## Risks

The function assumes contexts from different policies do not meet; otherwise the same invalid string or numeric tuple could mean different policy symbols. Callers must keep `len` and `str` semantics consistent: nonzero length means string-based invalid context.

## Test/Build Signals

Useful signals include stable SID/context hash lookup behavior, equal contexts producing equal hashes, invalid string contexts hashing by string contents, and MLS category changes affecting hashes.
