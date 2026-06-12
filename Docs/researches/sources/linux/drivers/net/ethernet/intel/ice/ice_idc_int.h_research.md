# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_idc_int.h

## Purpose
`ice_idc_int.h` is the internal header for ICE inter-driver communication. It exposes only the ICE-to-RDMA event forwarding hook while importing the Intel IIDC RDMA type definitions needed for the callback signature.

## Important APIs/Data Structures
- Includes `<linux/net/intel/iidc_rdma.h>` and `<linux/net/intel/iidc_rdma_ice.h>`.
- Forward declares `struct ice_pf`.
- Declares `ice_send_event_to_aux(struct ice_pf *pf, struct iidc_rdma_event *event)`.

## Control Flow
The header has no runtime flow. It is a protected declaration surface for IDC event forwarding.

## Dependencies
- Depends on Intel IIDC RDMA headers for `struct iidc_rdma_event`.
- Depends on `struct ice_pf` being defined later by ICE code that includes this header.

## Integration Points
- Included by ICE modules that need to notify the RDMA auxiliary driver about LAN-side events.
- Backed by the locking and auxiliary-device dispatch implementation in `ice_idc.c`.

## Risks
- The header intentionally exposes only event sending; adding broader IDC APIs here would expand coupling between ICE modules and RDMA internals.
- Callers must follow implementation constraints from `ice_send_event_to_aux()`, especially task-context execution.

## Test/Build Signals
- Include-path and type-resolution tests require the IIDC RDMA headers to be available.
- Link-time validation ensures the declaration matches `ice_idc.c`.
