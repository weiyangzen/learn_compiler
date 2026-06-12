# Research: sources/linux/include/xen/features.h

## Purpose
This header exposes Xen feature discovery state and a helper for querying feature bits reported by the hypervisor.

## Important APIs/Data Structures
`xen_setup_features` populates the exported `xen_features` byte array sized as `XENFEAT_NR_SUBMAPS * 32`. `xen_feature(int flag)` returns the stored value for a feature index.

## Control Flow
Early Xen initialization calls `xen_setup_features`, which queries Xen feature submaps elsewhere. Later code calls `xen_feature(flag)` to gate behavior on hypervisor-supported features.

## Dependencies
It includes `<xen/interface/features.h>` for feature identifiers and submap sizing. The helper assumes callers pass valid feature indices.

## Integration Points
It integrates hypervisor capability discovery with event, memory, PV, HVM, and driver code paths that need feature gating.

## Risks
`xen_feature` has no bounds check; invalid feature IDs can read past the feature array. Callers must not query features before `xen_setup_features` has run. Feature names and indices are ABI-defined by the public Xen header.

## Test/Build Signals
Build signals include successful compilation with Xen interface feature definitions. Runtime signals include populated feature bits matching hypervisor reports and feature-gated paths selecting expected behavior.
