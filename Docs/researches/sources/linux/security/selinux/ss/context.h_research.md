# Research: sources/linux/security/selinux/ss/context.h

## Purpose

This header defines the internal SELinux security context structure and inline helpers for copying, comparing, destroying, and manipulating MLS ranges within contexts.

## Important APIs/Data Structures

- `struct context` stores numeric user, role, type, optional invalid string representation, and `struct mls_range`.
- MLS helpers include `mls_context_init()`, `mls_context_cpy()`, low/high copy variants, `mls_context_glblub()`, `mls_context_equal()`, and `mls_context_destroy()`.
- General helpers include `context_init()`, `context_cpy()`, `context_destroy()`, `context_equal()`, and `context_compute_hash()`.

## Control Flow

Context copying duplicates numeric fields, optional invalid strings, and MLS bitmaps. Destroy paths clear numeric fields, free strings, and destroy both MLS category bitmaps. Equality first handles invalid string contexts by string/length, then compares numeric fields and MLS ranges. `mls_context_glblub()` computes the greatest lower bound/least upper bound overlap for two ranges when policy defaults request it.

## Dependencies

The header depends on `ebitmap.h`, `mls_types.h`, and `security.h` for category bitmaps, MLS range definitions, and kernel allocation constants.

## Integration Points

Security-server services use contexts for SID translation, access decisions, transition computation, MLS checks, and policy conversion. The inline helpers are used throughout policydb, sidtab, and services code.

## Risks

Copy helpers allocate with `GFP_ATOMIC`, so callers must handle `-ENOMEM`. Partial MLS copy failures clean up low-level category copies but callers still need to destroy the destination context on broader failure. Invalid contexts rely on `len`/`str` being set together.

## Test/Build Signals

Tests should cover context copy/destroy leak freedom, invalid string equality, MLS low/high/full copies, glblub failure for disjoint ranges, and hash/equality consistency.
