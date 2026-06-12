# Research: sources/linux/include/xen/interface/features.h

## Purpose
This header defines the feature-bit namespace returned by `XENVER_get_features`. It lets a guest adapt low-level behavior to Xen capabilities, including page-table writability, translated physical maps, HVM callback vectors, memory-op vnode support, ARM SMCCC support, unrestricted Linux RSDP placement, and direct-mapped versus non-direct-mapped domain layout.

## Important APIs/Data Structures
The file is macro-only. `XENFEAT_*` constants define bit positions in the feature bitmap, and `XENFEAT_NR_SUBMAPS` states that one feature submap is currently defined. Notable flags are `XENFEAT_auto_translated_physmap`, `XENFEAT_gnttab_map_avail_bits`, `XENFEAT_hvm_callback_vector`, `XENFEAT_hvm_safe_pvclock`, `XENFEAT_dom0`, `XENFEAT_not_direct_mapped`, and `XENFEAT_direct_mapped`.

## Control Flow
There is no executable control flow. Consumers query Xen, test individual bit positions, then select guest initialization or runtime paths. Several comments define fallback assumptions when newer direct-map feature flags are absent.

## Dependencies
This header has no includes. It depends only on consumers using the Xen version feature query contract and interpreting the returned bitmap consistently.

## Integration Points
The grant-table code can use `XENFEAT_gnttab_map_avail_bits`; HVM setup can use callback-vector and pvclock flags; memory-management code uses translated-physmap and direct-map flags to choose address-translation behavior; boot code can use the Linux RSDP restriction flag.

## Risks
Wrong feature-bit interpretation can corrupt page tables, choose invalid callback delivery, or make incorrect guest physical to machine address assumptions. Older Xen versions may not expose newer direct-map flags, so consumers must apply the documented fallback rules.

## Test/Build Signals
Build coverage is mainly compile-time inclusion and macro availability. Runtime signals are successful feature queries and guest boot paths that correctly handle both present and absent flags, especially translated-physmap and direct-map cases.
