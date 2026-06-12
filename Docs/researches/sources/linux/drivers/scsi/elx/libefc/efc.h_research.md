# Research: sources/linux/drivers/scsi/elx/libefc/efc.h

## Purpose
Acts as the umbrella libefc header for the listed sources. It pulls in the common types, core object definitions, state-machine declarations, command wrappers, and domain/nport/node/fabric/device/ELS APIs used by the discovery library.

## Important APIs/Data Structures
- `EFC_MAX_REMOTE_NODES` and `NODE_SPARAMS_SIZE` define node pool sizing and per-node service-parameter DMA size.
- `enum efc_scsi_del_initiator_reason` and `enum efc_scsi_del_target_reason` define delete reasons passed to the backend SCSI callback table.
- Trace macros `domain_sm_trace`, `domain_trace`, `node_sm_trace`, and `nport_sm_trace` standardize state-machine debug messages with object display names and `efc_sm_event_name`.

## Control Flow
This header has no runtime flow, but it shapes compilation order. Source files include `efc.h` to gain all libefc object definitions and peer state-machine prototypes, enabling direct transitions such as domain code entering fabric states or node code invoking ELS send helpers.

## Dependencies
Depends on `efc_common.h`, `efclib.h`, `efc_sm.h`, `efc_cmds.h`, `efc_domain.h`, `efc_nport.h`, `efc_node.h`, `efc_fabric.h`, `efc_device.h`, and `efc_els.h`. This broad inclusion makes type sharing simple but also couples most listed files to the full libefc API surface.

## Integration Points
Every listed libefc `.c` file includes this header either directly or through peer headers. The trace macros assume local variables named `domain`, `node`, `nport`, and `evt`, so they are tightly integrated with the state handler naming and local variable patterns.

## Risks
The all-in-one include style can hide dependency direction mistakes and increase rebuild blast radius. The trace macros depend on variable names in the caller scope, which is fragile during refactoring. `EFC_FC_ELS_DEFAULT_RETRIES` is also defined in `efclib.h`, so future changes must keep the duplicate macro values synchronized.

## Test/Build Signals
A compile of the listed libefc files is the main signal. Warnings or errors around missing local variables in trace macro call sites, duplicate macro definitions, or include-order issues would point back to this header.
