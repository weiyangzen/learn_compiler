# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/ibuf_ctrl_rmgr.c

## Purpose
This file implements a fixed-size input-buffer allocator for ISYS channel buffering.

## Important APIs/data structures
The static `ibuf_rsrc` tracks the free start offset, free size, active count, allocated handle count, and handles. Public APIs are `ia_css_isys_ibuf_rmgr_init()`, `ia_css_isys_ibuf_rmgr_uninit()`, `ia_css_isys_ibuf_rmgr_acquire()`, and `ia_css_isys_ibuf_rmgr_release()`.

## Control flow
Init zeros state and sets free size to `MAX_INPUT_BUFFER_SIZE`. Acquire rounds the requested size up to `IBUF_ALIGN`, first searches inactive handles large enough to reuse, then allocates a new handle from the free tail if capacity permits. Release scans active handles by start address and marks the matching handle inactive.

## Dependencies
It depends on ISYS public declarations, platform support, assertions, and `ibuf_ctrl_rmgr.h`.

## Integration points
`virtual_isys.c` calls this when creating channel ibuffers for image and metadata streams.

## Risks
The allocator is not thread-safe and never returns memory to the free tail; it only reuses inactive handles. `release()` ignores unknown addresses after assertion, which can mask release bugs in non-assert builds.

## Test/build signals
Tests should validate aligned allocation sizes, reuse of inactive larger handles, failure when handles or bytes are exhausted, and active count changes during release.
