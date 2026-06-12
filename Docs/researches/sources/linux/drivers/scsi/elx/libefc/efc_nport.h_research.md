# Research: sources/linux/drivers/scsi/elx/libefc/efc_nport.h

## Purpose
Declares the nport lifecycle, lookup, attach, vport-start API, and nport state handlers implemented in `efc_nport.c`.

## Important APIs/Data Structures
- `efc_nport_find`, `efc_nport_alloc`, `efc_nport_free`, and `efc_nport_attach` manage nport objects and FC_ID lookup.
- Declares state handlers for allocated, attached, shutdown wait, port-free wait, vport init, vport allocation wait, and vport allocated states.
- `efc_vport_start` starts pending vport specs after domain readiness.

## Control Flow
Domain code allocates and transitions physical nports, while vport code allocates nports from saved specs and moves through vport allocation/attach states. Shutdown transitions wait for child-node and hardware free completion.

## Dependencies
Requires `struct efc_domain`, `struct efc_nport`, `struct efc_sm_ctx`, and `enum efc_sm_event` from libefc core headers.

## Integration Points
Included by `efc.h`; used by domain, fabric, and frame-dispatch code. The attach function stores nports in the domain lookup, which domain dispatch later uses for D_ID routing.

## Risks
Externally visible internal state handlers allow transitions from outside `efc_nport.c`; callers must ensure hardware command submission and state transitions stay paired.

## Test/Build Signals
Compile coverage should ensure definitions match declarations. Runtime traces should confirm nport allocation, attach, vport FDISC, attached callback entry/exit, shutdown, and port free completion.
