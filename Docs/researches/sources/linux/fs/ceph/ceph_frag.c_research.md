# Research: sources/linux/fs/ceph/ceph_frag.c

## Purpose

`ceph_frag.c` implements ordering for Ceph fragment identifiers. Fragment ids encode a value and a bit width, and this file provides a comparison routine used wherever fragments must be sorted or searched.

## Important APIs and Data Structures

- `ceph_frag_compare(__u32 a, __u32 b)` compares two encoded fragment ids.
- It relies on `ceph_frag_value()` and `ceph_frag_bits()` from Ceph type helpers to extract the sortable components.
- The fragment id itself is a 32-bit encoded value supplied by Ceph common types.

## Control Flow

- Extract the fragment value from both ids.
- Return `-1` or `1` if the values differ.
- If values are equal, extract and compare the fragment bit widths.
- Return `0` only when both value and bit width match.

## Dependencies

- Includes `linux/ceph/types.h` for fragment encoding helpers and `linux/module.h` for normal kernel compilation context.
- Does not depend on other CephFS local source files in this group.

## Integration Points

- Provides a stable comparator for Ceph fragment ids, likely used by directory-fragment or metadata structures that need deterministic ordering.
- The comparator's ordering is value-first, then bits, matching the encoded fragment abstraction rather than raw integer ordering.

## Risks

- Any change in `ceph_frag_value()` or `ceph_frag_bits()` encoding semantics would directly affect this comparator.
- Sorting by raw id instead of this comparator elsewhere could disagree with this file's intended ordering.
- The function is intentionally small; mistakes would manifest as fragment lookup/sort instability rather than local resource leaks.

## Test/Build Signals

- Build coverage is straightforward because the file has a single exported comparator.
- Useful tests are table-driven comparisons: smaller/larger values, equal values with smaller/larger bit widths, and exact equality.
