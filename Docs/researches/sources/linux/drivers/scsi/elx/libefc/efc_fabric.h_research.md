# Research: sources/linux/drivers/scsi/elx/libefc/efc_fabric.h

## Purpose
Declares fabric-facing state handlers and helpers for fabric login, name-server interaction, fabric-controller RSCN processing, and point-to-point login.

## Important APIs/Data Structures
- Fabric and vport state declarations for FLOGI/FDISC and domain/nport attach waits.
- Name-server state declarations for PLOGI, RFT_ID, RFF_ID, GID_PT, idle, logo, and delayed GID_PT handling.
- Fabric-controller declarations for SCR and RSCN handling.
- P2P declarations for FLOGI accept completion, PLOGI response, domain attach, and node attach.
- Helpers `efc_p2p_setup`, `efc_fabric_set_topology`, and `efc_fabric_notify_topology`.

## Control Flow
The header exposes the transition targets used after domain allocation and vport allocation. Fabric login determines topology, name-server states perform registration/discovery, and P2P states coordinate winner-specific domain attach and peer login.

## Dependencies
Includes FC ELS, FC frame, and FC name-server headers. Requires libefc state-machine and node/nport/domain types from surrounding includes.

## Integration Points
`efc_domain.c` transitions the fabric node to `__efc_fabric_init`. `efc_nport.c` transitions vport fabric nodes to `__efc_vport_fabric_init`. `efc_device.c` calls topology helpers when handling inbound FLOGI/PLOGI races.

## Risks
The large number of externally declared state handlers exposes internal state-machine structure to other modules. Incorrect use can skip required ELS sends or attach waits. `__efc_ns_logo_wait_rsp` is declared here but not apparent in the listed implementation excerpt, so full build verification is needed for declaration/definition consistency.

## Test/Build Signals
Compile should ensure every declaration is implemented or intentionally unused. State-trace runtime logs are the main signal for FLOGI, FDISC, name-server, SCR/RSCN, and P2P sequences.
