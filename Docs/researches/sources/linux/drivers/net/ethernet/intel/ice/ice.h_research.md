# Research: sources/linux/drivers/net/ethernet/intel/ice/ice.h

## Purpose
This is the central private header for the ice driver. It gathers core constants, feature/state enums, PF/VSI/channel/scheduler-facing data structures, inline helpers, and broad driver function prototypes used across the source tree.

## Important APIs/Data Structures
- Constants define descriptor limits, queue limits, interrupt sizing, MTU, switch filter priorities, reset waits, aRFS table size, and aggregate node ID ranges.
- `enum ice_feature`, `enum ice_pf_state`, `enum ice_vsi_state`, `enum ice_pf_flags`, and `enum ice_misc_thread_tasks` define major feature, lifecycle, reset, and service-task bitmaps.
- `struct ice_vsi` is the main virtual station interface object, holding netdev, rings, q_vectors, queue counts, RSS state, aRFS resources, XDP state, TC config, VF/SF associations, stats, and scheduler/port info.
- `struct ice_pf` is the central PF object, holding PCI/device pointers, adapter pointer, devlink regions/port, IRQ trackers, VSI arrays, switch/eswitch state, feature/state/flag bitmaps, work/timer state, locks, PTP/GNSS/RDMA/health/devlink-related state, hardware object, stats, reset counters, queues, and dynamic SF xarrays.
- `struct ice_q_vector`, `struct ice_channel`, `struct ice_tc_cfg`, `struct ice_qs_cfg`, and `struct ice_netdev_priv` define interrupt, ADQ/channel, traffic class, queue allocation, and netdev-private state.
- Inline helpers retrieve PF/VSI objects, enable interrupts, inspect XDP/TxTime/switchdev/ADQ state, and access XSK pools.

## Control Flow
This header has no standalone execution flow, but it shapes the driver lifecycle. PF setup allocates and initializes `struct ice_pf`, creates VSIs, registers devlink/netdev/auxiliary devices, and starts service tasks. Runtime code tests and sets state/flag bitmaps, uses inline helpers to locate PF/VSI objects, and calls declared functions for load/unload, reset, queue setup, RSS, Flow Director, XDP, RDMA, debugfs, VLAN, stats, and DCB-related behavior.

## Dependencies
The header includes many kernel networking, PCI, XDP, devlink, auxiliary bus, PTP, DPLL/GNSS, and driver-local headers. It directly ties together data from `ice_adapter`, `ice_arfs`, `ice_ptp`, `ice_virtchnl`, `ice_eswitch`, `devlink/health`, and AdminQ/hardware headers.

## Integration Points
Every listed implementation file depends on this header for `struct ice_pf`, `struct ice_vsi`, helper macros, and prototypes. Devlink code uses PF devlink regions/port, MSI-X values, flags, and feature checks. aRFS code uses VSI aRFS members and PF lookup helpers. Adapter code links PFs to shared adapter state.

## Risks
- Because this is a broad private header, changes have high compile and runtime blast radius.
- State and flag enum ordering matters for logic such as nominal-state checks and bitmap sizes.
- Inline helpers assume specific PF/VSI layout, such as the main VSI at `pf->vsi[0]`.
- Many fields are protected by different locks; misuse can introduce races in queue, reset, devlink, eswitch, or service-task code.
- Header coupling can hide dependencies and increase rebuild scope.

## Test/Build Signals
The strongest signal is a full driver build because this header is transitively included widely. Focused signals include successful compilation of devlink, aRFS, adapter, reset, queue, XDP, RDMA, and eswitch code; runtime PF probe/load/unload; reset recovery; VSI creation; netdev open/stop; devlink registration; and absence of bitmap index or struct layout warnings.
