# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_pfvf_vf_msg.c

## Purpose
Implements higher-level VF-side control messaging: PF init/shutdown/restart notifications, compatibility negotiation, capability discovery, and ring-to-service map retrieval.

## Important APIs/Data Structures
Exports `adf_vf2pf_notify_init`, `adf_vf2pf_notify_shutdown`, `adf_vf2pf_notify_restart_complete`, `adf_vf2pf_request_version`, `adf_vf2pf_get_capabilities`, and `adf_vf2pf_get_ring_to_svc`.

## Control Flow
The VF sends simple control events to the PF and tracks `ADF_STATUS_PF_RUNNING`. Version negotiation sends a compatibility request and interprets the PF response bits. Capability and ring-map queries fetch block messages over the VF protocol, then parse versioned payloads to update hardware-data fields such as clock frequency, capability masks, extended DC capabilities, and ring-to-service map.

## Dependencies
Uses VF transport helpers from `adf_pfvf_vf_proto.c`, bitfield helpers, PF/VF protocol structs, and local device status/hardware-data fields.

## Integration Points
Invoked during VF startup and PF/VF synchronization before the VF fully configures services and ring mappings.

## Risks
The code must accept older/newer PF payload versions while avoiding truncated reads. Mis-parsing versioned payload lengths would corrupt hardware capability state.

## Test/Build Signals
Successful VF bring-up against a PF, correct capability masks, and correct ring-to-service mapping are the key runtime signals.
