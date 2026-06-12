# Research: sources/linux/drivers/scsi/lpfc/lpfc_vport.h

## Purpose
`lpfc_vport.h` declares the lpfc virtual port public interface and legacy vport information structures. It provides constants for vport API versioning, states, failure reasons, create options, return codes, and function prototypes used by the lpfc driver and FC transport integration.

## Important APIs/Data Structures
`struct vport_info` describes an existing physical or virtual link. It reports supported API versions, link type, state, failure reason, previous failure reason, WWNN/WWPN, associated `Scsi_Host`, and physical-port-only resource counts for vports and RPIs. `struct vport_data` carries create input including API version, options such as `VPORT_OPT_AUTORETRY`, WWNN/WWPN, and the output `vport_shost`.

The declared functions are `lpfc_vport_create()`, `lpfc_vport_delete()`, `lpfc_vport_getinfo()`, `lpfc_vport_tgt_remove()`, `lpfc_create_vport_work_array()`, `lpfc_destroy_vport_work_array()`, `lpfc_alloc_vpi()`, and `lpfc_vport_set_state()`. The header also defines `DID_VPORT_ERROR` for VPORT-specific SCSI host-byte failures and a `struct vport_cmd_tag` command wrapper containing create and info payloads.

## Control Flow
The header defines interfaces, not executable flow. The expected lifecycle is create data/options entering `lpfc_vport_create()`, state transitions reported via `lpfc_vport_set_state()`, optional work-array enumeration for HBA-wide operations, and cleanup through `lpfc_vport_delete()`. The resource count fields in `vport_info` distinguish physical-link capabilities from virtual-link state.

## Dependencies
It depends on FC transport types (`struct fc_vport`, `enum fc_vport_state`) and SCSI host types (`struct Scsi_Host`) supplied by including translation units. It also references lpfc core types such as `struct lpfc_hba` and `struct lpfc_vport`.

## Integration Points
`lpfc_vport.c` implements most prototypes. SCSI/FC transport code calls create/delete/state operations, while lpfc worker code uses the vport array helpers to safely traverse active vports. Error codes and state values bridge driver-private outcomes to user-visible vport state and SCSI command status.

## Risks
The legacy `vport_info`/`vport_data` structures duplicate some FC transport concepts and can drift from the implementation if fields are no longer populated. Return codes are negative but not standard Linux errno values for all cases, so callers must treat them as lpfc-specific API codes. `DID_VPORT_ERROR` is a host-byte code and must not be confused with errno.

## Test/Build Signals
Compilation verifies that prototypes match `lpfc_vport.c` and other callers. Runtime signals include FC transport vport create/delete operations returning the documented codes, state transitions visible through transport state, and work-array users balancing `scsi_host_get()`/`scsi_host_put()`.
