# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/health.h

## Purpose
This header defines the shared data and prototypes for ice devlink health reporting. It is the interface between event sources in the driver and the reporter implementation in `health.c`.

## Important APIs/Data Structures
- `enum ice_mdd_src` enumerates MDD sources: Tx PQM, Tx TCLAN, Tx TDPU, and Rx.
- `struct ice_health` stores devlink health reporter pointers for FW, MDD, port, and Tx hang reports.
- `struct ice_health::tx_hang_buf` is a tagged preallocated buffer for Tx hang data captured in a non-sleeping context.
- `fw_status` and `port_status` cache the last firmware health status entries for diagnose/dump callbacks.
- Public functions cover event processing, reporter init/deinit/clear, Tx hang preparation/reporting, and MDD reporting.

## Control Flow
The typical flow is `ice_health_init()` during PF setup, event calls into `ice_process_health_status_event()` or explicit MDD/Tx hang report helpers while running, `ice_health_clear()` after reset recovery, and `ice_health_deinit()` during teardown.

## Dependencies
The header forward-declares `struct ice_aqc_health_status_elem`, `struct ice_pf`, `struct ice_tx_ring`, and `struct ice_rq_event_info`, and includes Linux integer types. It depends conceptually on devlink health reporter types through stored pointers in `struct ice_health`.

## Integration Points
`struct ice_pf` embeds `struct ice_health`, making this header part of the PF state model. Firmware AdminQ event handlers, MDD detection code, and Tx timeout/hang code use the prototypes here to report health data without depending on the implementation details.

## Risks
The Tx hang buffer stores pointers and scalar snapshots separately; producers and reporters must preserve valid ring lifetime. Deinit must be coordinated with event delivery so stale reporter pointers are not used. Forward declarations keep the header light but require implementation files to include the full definitions before dereferencing.

## Test/Build Signals
Compile-time signals are correct inclusion by PF, event, and timeout code without circular dependencies. Runtime signals are reporter allocation during init, no report attempts after deinit, and healthy-state updates after reset.
