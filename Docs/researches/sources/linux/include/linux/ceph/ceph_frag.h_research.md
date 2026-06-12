# Research: sources/linux/include/linux/ceph/ceph_frag.h

## Purpose
Provides inline helpers for Ceph directory fragment identifiers. A fragment encodes a subset of a 24-bit hash space plus an 8-bit prefix-length field, allowing directories to split into child fragments while preserving logical hash-space traversal.

## Important APIs/Data Structures
- `ceph_frag_make(b, v)` constructs the encoded 32-bit fragment.
- `ceph_frag_bits()`, `ceph_frag_value()`, `ceph_frag_mask()`, and `ceph_frag_mask_shift()` extract encoding components.
- `ceph_frag_contains_value()` tests whether a hash belongs to a fragment.
- `ceph_frag_make_child()`, `ceph_frag_is_leftmost()`, `ceph_frag_is_rightmost()`, and `ceph_frag_next()` support split traversal.
- `ceph_frag_compare()` is declared for logical ordering.

## Control Flow
All helpers are pure arithmetic except the external comparator. Consumers compute fragment masks, check hash containment, derive child fragments during split handling, and walk adjacent fragments using `ceph_frag_next()`.

## Dependencies
Uses kernel integer and bool types. It is referenced by `types.h` and CephFS metadata structures that encode directory fragment trees.

## Integration Points
CephFS MDS reply parsing and directory readdir logic use these helpers to interpret `ceph_frag_tree_head`, split records, and hash-ordered directory enumeration.

## Risks
`ceph_frag_make()` assumes `b` is within the 0..24 range; invalid bit counts can produce undefined shift behavior or nonsensical masks. Numeric sorting of encoded fragments is explicitly wrong because the bit count occupies the high byte; callers must use logical compare helpers.

## Test/Build Signals
Build signals are inline-user compile failures. Behavioral tests should cover root fragments, child generation, left/right edge fragments, containment checks at boundary hash values, and logical ordering through `ceph_frag_compare()`.
