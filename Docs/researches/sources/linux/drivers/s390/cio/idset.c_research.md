# Research: sources/linux/drivers/s390/cio/idset.c

## Purpose
`idset.c` implements a compact bitmap set for subchannel IDs. It is used by CSS scanning/evaluation code to track which subchannels remain to be processed.

## Important APIs and Data Structures
- Defines private `struct idset { int num_ssid; int num_id; unsigned long bitmap[]; }`.
- Provides `idset_sch_new()`, `idset_free()`, `idset_fill()`, `idset_sch_add()`, `idset_sch_del()`, `idset_sch_del_subseq()`, `idset_sch_contains()`, `idset_is_empty()`, and `idset_add_set()`.
- Uses `max_ssid` and `__MAX_SUBCHANNEL` to size subchannel sets.

## Control Flow
- Allocation computes bitmap bytes with `bitmap_size(size_mul(...))`, stores dimensions, and clears the bitmap.
- Subchannel add/delete/contains map `(ssid, sch_no)` to a flat bit index.
- `idset_sch_del_subseq()` clears all subchannel numbers from a given `schid` through the end of the same SSID.
- `idset_add_set()` ORs one set into another up to the smaller flattened length.

## Dependencies
- Depends on Linux bitmap helpers, vmalloc/vfree, bitops, and CSS globals from `css.h`.
- Public declarations live in `idset.h`.

## Integration Points
- CSS discovery and evaluation code can use these sets for worklist-style tracking without exposing the bitmap layout.
- Subchannel IDs are represented by `struct subchannel_id` from s390 headers.

## Risks
- There is no bounds checking on `ssid` or `sch_no`; callers must supply IDs within the allocated range.
- `idset_fill()` sets padding bits as well as valid bits, which is fine only if all operations use bounded bitmap lengths.
- `idset_sch_del_subseq()` clears only within one SSID, not later SSIDs.

## Test/Build Signals
- Build coverage is simple but should include `size_mul()` and bitmap API availability.
- Tests should verify add/delete/contains, fill/empty behavior, subsequent deletion at start/middle/end of an SSID, and OR behavior with differently sized sets.
