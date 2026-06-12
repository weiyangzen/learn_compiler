# Research: sources/linux/drivers/xen/features.c

## Purpose
This file queries Xen feature flags and stores them in the global `xen_features` array for other Xen subsystems.

## Important APIs and Data Structures
`xen_features` is an exported read-mostly byte array sized for all Xen feature submaps. `xen_setup_features()` fills it using `XENVER_get_features`. The local `chk_required_feature()` macro panics if required PV-domain features are missing.

## Control Flow
`xen_setup_features()` iterates through feature submaps, calls `HYPERVISOR_xen_version()`, and expands each 32-bit feature bitmap into byte entries. For PV guests it then validates required features: preserved accessed/dirty bits for page-table updates and grant-table available bits.

## Dependencies
The file depends on Xen version hypercalls, Xen feature constants, `xen_pv_domain()`, and the public `<xen/features.h>` consumers that read `xen_features`.

## Integration Points
Other Xen code uses `xen_feature()` against the exported `xen_features` data. Event handling, grant tables, PV MMU code, and HVM/PV mode-specific code paths rely on these flags to decide whether hypervisor features are available.

## Risks
Feature discovery silently stops on the first failed submap query, so later submaps remain false. Missing required PV features cause an intentional panic because the kernel assumes at least the listed Xen capabilities.

## Test and Build Signals
Build signals are simple: Xen headers must define `XENFEAT_NR_SUBMAPS` and feature IDs. Runtime signals include successful boot-time feature discovery, no required-feature panic for supported Xen versions, and downstream code seeing expected feature bits for the active guest mode.
