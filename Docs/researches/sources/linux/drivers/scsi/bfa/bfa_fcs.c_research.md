# Research: sources/linux/drivers/scsi/bfa/bfa_fcs.c

## Purpose
Implements the main Fibre Channel Services control plane for the bfa driver. It attaches FCS to the BFA core, manages the base fabric state machine, handles link events, performs FLOGI/no-fabric/loop topology transitions, routes unsolicited frames, initializes symbolic names, tracks vports, and coordinates stop/delete completion.

## Important APIs/Data Structures
Public APIs include `bfa_fcs_attach`, `bfa_fcs_init`, `bfa_fcs_update_cfg`, `bfa_fcs_stop`, `bfa_fcs_exit`, `bfa_fcs_pbc_vport_init`, `bfa_fcs_driver_info_init`, fabric module start/stop/link events, vport add/delete/lookup, VF lookup and port enumeration, unsolicited frame routing, fabric name update, and switch OUI lookup. The file operates primarily on `struct bfa_fcs_s`, `struct bfa_fcs_fabric_s`, `struct bfa_fcs_lport_s`, and `struct bfa_fcs_vport_s`.

## Control Flow
Attach registers physical-port and unsolicited-frame callbacks, initializes FC frame builders, allocates an LPS object, initializes fabric wait counters, sets the fabric state to `uninit`, and attaches the base logical port. `bfa_fcs_init` sends fabric create, which initializes base port WWNs/roles and moves the fabric toward created state. Module start checks link state and topology: loop ports become online directly with an ALPA-derived PID, while non-loop ports issue FLOGI through LPS.

FLOGI completion updates statistics, fabric name, BB credits, NPIV/auth flags, and either continues switched-fabric setup or enters no-fabric N2N mode. Online notification propagates to the base port before vports; offline notification propagates to vports before the base port. Stop and delete paths use wait counters to stop/delete vports and the base port, optionally send FLOGO, and return the fabric to the created or uninit states.

Unsolicited frame flow first unwraps VFT headers and maps VF IDs, then routes to fabric, base lport, matching vport, or base lport for non-switched topologies. Fabric-addressed FLOGI frames are consumed by fabric logic, including loopback detection and N2N FLOGI ACC generation.

## Dependencies
Depends on `bfad_drv.h`, `bfad_im.h`, `bfa_fcs.h`, and `bfa_fcbuild.h`. Runtime dependencies include BFA LPS login services, FC port topology/link APIs, BFA timers and wait counters, FC frame builders/parsers, unsolicited frame APIs, bfad completion objects, driver vendor event posting, vport and lport modules declared in the FCS header, and Fibre Channel protocol constants.

## Integration Points
Physical port link notifications enter through `bfa_fcs_port_event_handler`. Firmware/UF receive registration calls `bfa_fcs_uf_recv`, which delegates to fabric and lport/rport processing. `bfa_fcs_lport_*` and `bfa_fcs_vport_*` functions are called to propagate online/offline/delete/stop events. Driver information initialized here is reused by FDMI and symbolic-name code. Management callers use VF and vport lookup helpers to enumerate local ports or resolve LUN-mask WWNs.

## Risks
Fabric state is sensitive to asynchronous link, LPS, timer, stop, and delete events. Incorrect wait-counter balancing can hang stop or exit. VFT handling assumes frame lengths and VF IDs are valid before forwarding. `bfa_fcs_vf_lookup` only returns the base fabric for `FC_VF_ID_NULL`, so virtual fabric support is intentionally minimal in this file. Symbolic-name builders depend on bounded string operations but still compose multiple fields into fixed-size names. Loopback and no-fabric handling share FLOGI paths and can regress direct-attach behavior if event ordering changes.

## Test/Build Signals
Build with the bfa driver and FCS modules enabled. Behavioral tests should cover attach/init/start/stop/exit, link-up and link-down in loop and point-to-point modes, FLOGI success/retry/reject/no-fabric/loopback paths, vport add/delete wait-counter balancing, VFT-tagged and untagged unsolicited frames, unknown VF frame drops, N2N FLOGI ACC generation, symbolic-name construction, and fabric name change AEN posting.
