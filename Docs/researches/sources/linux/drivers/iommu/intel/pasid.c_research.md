# Research: sources/linux/drivers/iommu/intel/pasid.c

## Purpose
Manages per-device Intel VT-d scalable-mode PASID tables and PASID entries for first-level, second-level, pass-through, nested, dirty-tracking, and context-table programming.

## Important APIs/Data Structures
Exports `intel_pasid_alloc_table()`, `intel_pasid_free_table()`, `intel_pasid_get_table()`, `intel_pasid_setup_first_level()`, `intel_pasid_setup_second_level()`, `intel_pasid_setup_dirty_tracking()`, `intel_pasid_setup_pass_through()`, `intel_pasid_setup_nested()`, `intel_pasid_tear_down_entry()`, `intel_pasid_setup_sm_context()`, and `intel_pasid_teardown_sm_context()`. Key data structures are `struct pasid_table`, `struct pasid_dir_entry`, and `struct pasid_entry` from `pasid.h`.

## Control Flow
Allocation sizes a PASID directory from device PASID capability and global `intel_pasid_max_id`, then lazily allocates 4K PASID entry pages in `intel_pasid_get_entry()`. Setup paths lock the IOMMU, reject already-present entries, clear and populate the selected PASID entry, unlock, then flush caches and relevant hardware translation caches. Teardown clears present, flushes PASID/IOTLB/devTLB state, optionally drains PRQ, then clears the entry or leaves FPD during fault-ignore teardown. Context setup installs the PASID directory into scalable-mode context entries, handles copied kdump contexts with broad invalidations, and programs ATS/PASID/PRI capability bits.

## Dependencies
Uses Intel IOMMU core context helpers, queued invalidation, PCI ATS, domain ID lookup, second-stage page-table metadata, page allocation from `iommu-pages.h`, and PASID bitfield accessors from `pasid.h`.

## Integration Points
Called by SVA, nested translation, DMA domain attach, scalable-mode context initialization, and teardown paths. PRQ draining connects PASID teardown to `prq.c`. Device TLB invalidation connects to PCI ATS state and quirks.

## Risks
Ordering is critical: present-bit transitions must be paired with cache, PASID-cache, IOTLB, and devTLB invalidations. Lazy directory population uses atomic compare-exchange and must not race with teardown. This subset has apparent duplicate `return 0;` statements and a duplicated `return;` in `devtlb_invalidation_with_pasid()`, which are source-quality/build-signal concerns.

## Test/Build Signals
Runtime coverage includes SVA bind/unbind, nested PASID attach, scalable-mode context setup, dirty tracking toggles, ATS device invalidation, kdump copied contexts, and PRQ drain. Build depends on Intel IOMMU scalable-mode definitions and PASID header consistency.
