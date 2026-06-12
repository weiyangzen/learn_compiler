# Research: sources/linux/arch/s390/include/asm/gmap_helpers.h

## Purpose
Declares helper routines used by the s390 guest-mapping (`gmap`) layer, especially for page invalidation and copy-on-write coordination.

## Important APIs/data structures
Exports `gmap_helper_zap_one_page()`, `gmap_helper_discard()`, `gmap_helper_disable_cow_sharing()`, and `gmap_helper_try_set_pte_unused()`. The only exposed state carrier is `struct mm_struct`.

## Control flow
This header only declares functions. The names indicate a flow where guest mapping operations can zap a single page, discard a range, globally disable COW sharing, or opportunistically mark PTEs unused during guest-memory management.

## Dependencies
Relies on MM types from the surrounding include graph; it intentionally stays thin and does not pull in broad KVM headers directly.

## Integration points
Likely consumed by s390 KVM/`gmap` memory management code that cannot keep the full helper logic in generic MM paths. The presence of a COW-sharing hook lines up with `mm_context_t.allow_cow_sharing`.

## Risks
Because the file is only declarations, the main risk is interface drift: callers and implementations must agree on MM locking, range semantics, and whether these helpers may sleep or flush TLB state. Misuse would affect guest memory correctness.

## Test/build signals
Build-time linkage from gmap/KVM MM code is the immediate signal. Runtime coverage would come from guest memory invalidation, discard, and write-protection scenarios rather than from standalone tests tied to this header.
