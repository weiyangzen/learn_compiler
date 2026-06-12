# Research: sources/linux/drivers/staging/media/atomisp/pci/base/refcount/interface/ia_css_refcount.h

## Purpose
Declares a CSS-side reference-counting service for `ia_css_ptr` allocations.

## Important APIs/Data Structures
Defines `clear_func` and declares init/uninit, increment, decrement, single-reference query, clear-by-id, and validity query APIs.

## Control Flow
No executable flow in the header. The contract is table-based: initialize capacity first, increment pointers under an owner id, decrement to free, and clear all entries for an id when tearing down an owner.

## Dependencies
Depends on `type_support.h`, `system_local.h`, `ia_css_err.h`, and `ia_css_types.h`.

## Integration Points
Used by CSS memory-management paths that allocate HMM-backed buffers and need shared ownership tracking across pipeline objects.

## Risks
The API does not expose locking. Callers must avoid concurrent unsynchronized updates and must pass consistent ids or operations fail.

## Test/Build Signals
Compile validates `ia_css_ptr` and id types. Runtime tests should cover init capacity, id mismatch rejection, decrement-to-free, clear callbacks, and invalid pointer queries.
