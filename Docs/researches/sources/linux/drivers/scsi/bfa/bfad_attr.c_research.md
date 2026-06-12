# Research: sources/linux/drivers/scsi/bfa/bfad_attr.c

## Purpose
`bfad_attr.c` exposes QLogic/Brocade BFA Fibre Channel adapter state to the Linux FC transport and SCSI sysfs layers. It supplies `fc_function_template` callbacks for host, target, rport, vport, statistics, LIP, and BSG integration, and defines host/vport sysfs attribute groups used by the SCSI host templates in `bfad_im.c`.

## Important APIs/Data Structures
- `bfad_im_fc_function_template` and `bfad_im_vport_fc_function_template` are the main exports consumed by `fc_attach_transport()`.
- Dynamic FC transport getters include `bfad_im_get_starget_port_id()`, node/port WWN getters, host port ID/type/state/speed/fabric-name getters, and active FC4 reporting.
- Statistics APIs are `bfad_im_get_stats()` and `bfad_im_reset_stats()`, which call `bfa_port_get_stats()` and `bfa_port_clear_stats()` with `struct bfad_hal_comp` completions.
- NPIV/vport operations are `bfad_im_vport_create()`, `bfad_im_vport_delete()`, `bfad_im_vport_disable()`, and `bfad_im_vport_set_symbolic_name()`.
- Sysfs show methods expose serial number, model, model description, node name, symbolic name, hardware/option ROM/firmware versions, number of ports, driver name/version, and discovered-port count.
- Attribute groups exported as `bfad_im_host_groups[]` and `bfad_im_vport_groups[]` are referenced by SCSI host templates.

## Control Flow
- FC transport invokes getter callbacks with a `Scsi_Host`, `scsi_target`, `fc_rport`, or `fc_vport`; the code recovers `struct bfad_im_port_s` from `shost->hostdata[0]` and then reaches the parent `struct bfad_s`.
- Target attributes use `bfad_get_itnim()` under `bfad->bfad_lock` to locate the initiator-target nexus, then copy FCID, node WWN, or port WWN into FC transport fields.
- Host attributes pull BFA/FCS state through helpers such as `bfa_fcport_get_attr()`, `bfa_fcs_lport_get_attr()`, `bfa_fcs_lport_get_fcid()`, and `bfa_fcs_lport_get_fabric_name()`.
- Statistics allocate a temporary BFA port stats union, submit an asynchronous HAL stats command under the driver spinlock, wait for completion, then translate BFA counters into `struct fc_host_statistics`.
- Vport creation converts FC transport WWNs to BFA WWN format, fills `struct bfa_lport_cfg_s`, calls `bfad_vport_create()`, looks up the created FCS vport, initializes the virtual host FC attributes, and links `fc_vport->dd_data` to the BFAD vport.
- Vport deletion marks the BFAD port for deletion, starts FCS vport deletion, waits on the vport completion, then frees the SCSI host and BFAD vport bookkeeping.

## Dependencies
- Includes `bfad_drv.h` for core BFAD data structures, global module parameters, and driver helper declarations.
- Includes `bfad_im.h` for IM port/nexus definitions, BSG entry points, host group declarations, and speed helpers.
- Depends heavily on Linux FC transport APIs (`fc_host_*`, `fc_starget_*`, `fc_vport_*`, `fc_remote_port_*`) and SCSI host/device conversion helpers.
- Uses BFA/FCS service APIs for adapter, port, lport, vport, stats, and path timeout data.

## Integration Points
- `bfad_im.c` attaches these templates during module initialization and references the sysfs groups from physical and vport SCSI host templates.
- BSG support is wired through `.bsg_request = bfad_im_bsg_request` and `.bsg_timeout = bfad_im_bsg_timeout` in the physical-port FC function template.
- Vport operations bridge Linux NPIV requests into BFAD/FCS vport creation and deletion.
- Sysfs attributes become visible under the SCSI host device through the host template `.shost_groups`.

## Risks
- Many callbacks assume `shost->hostdata[0]`, `fc_vport->dd_data`, and nested BFAD pointers are valid; teardown races must be controlled by the higher-level IM/vport lifecycle.
- Some string copies use `strcpy()` into fixed-size ABI/driver buffers where safety depends on upstream bounded source sizes.
- `bfad_im_get_stats()` and reset paths wait synchronously for firmware/HAL completion; a lost callback would block the sysfs/transport caller.
- `bfad_im_vport_disable()` calls FCS start/stop without taking `bfad_lock`, unlike nearby vport operations, so concurrency expectations are delegated to the FCS layer.
- Discovered-port counting allocates a fixed 2048-entry array with `GFP_ATOMIC` in a sysfs show path; failure returns a text `"Failed"` instead of a negative errno.

## Test/Build Signals
- Compile coverage should verify the FC transport template field names match the target kernel API, especially `.issue_fc_host_lip`, vport callbacks, BSG hooks, and attribute group declarations.
- Runtime signals include populated `/sys/class/scsi_host/host*/` BFAD attributes, correct `fc_host` values, working NPIV create/delete/disable, and successful BSG vendor request routing.
- Stats and LIP paths require hardware or a HAL test harness because they depend on asynchronous BFA completion callbacks.
