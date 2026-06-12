# Research: sources/linux/include/drm/display/drm_dp_mst_helper.h

## Purpose
This header declares DRM helpers for DisplayPort Multi-Stream Transport topology discovery, sideband messaging, virtual channel payload allocation, remote AUX/I2C access, connector lifecycle, and atomic state integration.

## Important APIs/data structures
- Optional debug ref-tracking structures record topology get/put history.
- `enum drm_dp_mst_payload_allocation` tracks local/DFP/remote/none payload allocation state.
- `struct drm_dp_mst_port` represents a topology port with krefs, port attributes, child branch, AUX channel, parent/mgr pointers, connector, cached EDID, and FEC capability.
- `struct drm_dp_mst_branch` represents a branch device with krefs, RAD/LCT, port list, parent port, manager, and GUID.
- Sideband structures model headers, receive assembly, request/reply bodies, ACK/NAK payloads, remote DPCD/I2C transactions, payload allocation, resource status, and encryption status.
- `struct drm_dp_sideband_msg_tx` tracks one queued sideband transmission.
- `struct drm_dp_mst_topology_cbs` lets drivers add connectors and poll HPD IRQs.
- `struct drm_dp_mst_atomic_payload`, `struct drm_dp_mst_topology_state`, and `struct drm_dp_mst_topology_mgr` are the atomic payload/topology state and manager objects.
- Public APIs initialize/destroy managers, enable MST, handle HPD IRQs, detect ports, read EDID, compute PBN/slots, add/remove payloads, read/write remote DPCD, register connectors, get atomic topology/payload state, allocate/release time slots, enable DSC, perform MST atomic checks, send PHY power and stream encryption queries, and iterate MST managers in atomic state.

## Control flow
A DP driver initializes one topology manager per MST-capable root connector. On MST enable, the manager probes the branch topology through sideband messages, creates ports/connectors through callbacks, and processes HPD IRQ/up requests. Atomic check allocates VCPI/time slots and validates bandwidth; atomic commit adds/removes payloads in split part1/part2 operations and waits for dependencies when needed. Remote DPCD/I2C reads use port AUX objects backed by sideband requests.

## Dependencies
The header includes Linux types, `drm_dp_helper.h`, DRM atomic, and fixed-point helpers. It relies on DRM private objects/states, connectors, EDID, modeset acquire contexts, seq files, workqueues, mutexes, wait queues, krefs, GUIDs, lists, and optional stackdepot debug support.

## Integration points
MST-capable DP drivers use this header for topology management, connector creation, remote AUX, atomic bandwidth allocation, DSC over MST, HDCP stream encryption queries, and HPD IRQ handling. It also integrates with DRM atomic private object iteration through the provided macros.

## Risks
MST has complex lifetime and locking rules: topology refs, malloc refs, probe locks, delayed destroy lists, and atomic state dependencies must be respected. Payload start slots are undefined at check time and finalized during commit. Sideband message state can time out or receive NAKs. Incorrect bandwidth/PBN calculations can overcommit the link. Connector and EDID caching must survive topology churn.

## Test/build signals
Build signals include MST-capable drivers compiling with the manager, atomic, and connector helper APIs. Runtime signals include topology discovery, connector hotplug creation/removal, reliable sideband replies, remote EDID reads, correct VCPI/time-slot allocation, passing MST atomic checks, DSC payload handling, suspend/resume recovery, and debugfs topology dumps.
