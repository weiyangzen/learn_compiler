# Research: sources/linux/mm/kasan/report_tags.c

## Purpose
`report_tags.c` contains shared report-completion logic for tag-based KASAN modes. It uses the tag-based allocation/free stack ring to infer bug type and attach allocation/free stack tracks to `struct kasan_report_info`.

## Important APIs and Data Structures
- Main API: `kasan_complete_mode_report_info()`.
- Shared state: external `struct kasan_stack_ring stack_ring`.
- Per-entry data: `struct kasan_stack_ring_entry` with tagged `ptr`, `size`, `is_free`, and `track`.
- Classification helper: `get_common_bug_type()` returns `out-of-bounds` for wrapped ranges and `invalid-access` otherwise.

## Control Flow
If the report has no slab cache/object and no preassigned bug type, the function assigns a common bug type and returns. Otherwise it write-locks the stack ring, snapshots the current producer position, and scans backward through the bounded ring looking for entries whose untagged pointer equals the object, tag equals the access tag, and object size equals the cache object size.

The first matching free entry fills `free_track` and tends to classify the report as `slab-use-after-free`; the first matching allocation entry fills `alloc_track` and tends to classify it as `slab-out-of-bounds`. Duplicate alloc/free observations cause the search to stop because reuse has made history ambiguous. If no entry provides a type, common classification is used.

## Dependencies
This file depends on tag helpers `kasan_reset_tag()` and `get_tag()`, the stack-ring data produced by `tags.c`, atomic ring position reads, the ring read/write lock, slab cache object sizing, and common KASAN report structures.

## Integration Points
- Called by common `report.c` for tag-based modes after slab object lookup.
- Consumes allocation/free stack entries written by `kasan_save_alloc_info()` and `kasan_save_free_info()` in `tags.c`.
- Supplies report fields printed by the common object stack and bug-type printers.

## Risks
- Stack-ring lookup is explicitly best-effort: bounded capacity, object reuse with the same tag, and overwritten entries can misclassify or omit tracks.
- Ring locking uses write lock while scanning to block concurrent writers; changes to ring update ordering must preserve this consistency.
- If no matching stack entries exist, reports degrade to `invalid-access` unless the address range wraps.

## Test/Build Signals
- Build with tag-based KASAN modes and stack collection enabled/disabled.
- Tests should cover alloc-first out-of-bounds inference, free-first use-after-free inference, ring-overwrite fallback, and wrapped access-size classification.
