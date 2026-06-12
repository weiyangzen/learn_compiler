# Research: sources/linux/security/selinux/ss/mls_types.h

## Purpose

This header defines the basic MLS level and range types and inline dominance/equality helpers used by SELinux policy logic.

## Important APIs/Data Structures

- `struct mls_level` stores a sensitivity value and category ebitmap.
- `struct mls_range` stores low and high levels in `level[0]` and `level[1]`.
- `mls_level_eq()` compares sensitivity and categories.
- `mls_level_dom()` implements dominance as greater-or-equal sensitivity plus category containment.
- Macros define incomparability, between, and range containment checks.

## Control Flow

MLS validation and constraints use these helpers to compare levels. Range containment checks verify that one range's low/high bounds fit within another range's allowed interval. Category comparisons delegate to ebitmap containment/equality.

## Dependencies

The header depends on `security.h` for kernel/SELinux types and `ebitmap.h` for category sets.

## Integration Points

MLS operations, context helpers, constraint evaluation, user range setup, and NetLabel conversion all use these definitions.

## Risks

Sensitivity values are numeric policy indexes, so callers must validate them against policy symbol tables before relying on dominance. Category containment can be expensive for large sparse category sets and depends on correctly maintained ebitmap highbit/node ordering.

## Test/Build Signals

Tests should cover equality, dominance with category supersets, incomparability, between checks, and range containment at low/high boundaries.
