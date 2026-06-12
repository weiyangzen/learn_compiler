# Research: sources/linux/drivers/scsi/fnic/fip.c

## Purpose

`fip.c` implements fnic FIP discovery and recovery. It discovers FCoE VLANs, selects an FCF from advertisements, performs FIP-encapsulated FLOGI, starts FDLS discovery after login, maintains FCF/ENode/VN-port keep alives, handles Clear Virtual Link messages, and restarts discovery after timeouts or keep-alive loss.

## Important APIs/Data Structures

- `fnic_fcoe_reset_vlans()` clears `fnic->vlan_list` under `vlans_lock`.
- `fnic_fcoe_send_vlan_req()` sends a FIP VLAN request to the all-FCF MAC and starts `retry_fip_timer`.
- `fnic_fcoe_process_vlan_resp()` parses VLAN descriptors and appends `struct fcoe_vlan` entries.
- `fnic_fcoe_start_fcf_discovery()` sends FCF discovery solicitation on the selected VLAN.
- `fnic_fcoe_fip_discovery_resp()` processes solicited and unsolicited FCF advertisements, selects the lowest-priority available FCF, and manages FKA timers.
- `fnic_fcoe_start_flogi()` builds and sends a FIP LS/FLOGI request with an FDLS OXID.
- `fnic_fcoe_process_flogi_resp()` validates the FIP FLOGI response, frees the OXID, records FPMA/FCID/timers, registers the port ID, and enters FDLS discovery.
- `fnic_common_fip_cleanup()` deletes timers, removes FPMA, clears selected FCF state, clears FCID/timers, and resets VLANs.
- `fnic_fcoe_process_cvl()` validates CVL against selected FCF and assigned FPMA, runs cleanup/link-down handling, then restarts VLAN discovery.
- `fdls_fip_recv_frame()` demultiplexes FIP Ethernet frames by operation and subcode.
- Timer/work handlers include `fnic_work_on_fip_timer()`, `fnic_handle_fip_timer()`, `fnic_handle_enode_ka_timer()`, `fnic_handle_vn_ka_timer()`, `fnic_vlan_discovery_timeout()`, `fnic_work_on_fcs_ka_timer()`, and `fnic_handle_fcs_ka_timer()`.

## Control Flow

The normal path begins with `fnic_fcoe_send_vlan_req()`, which clears old VLANs, sends a VLAN request untagged, sets state to `FDLS_FIP_VLAN_DISCOVERY_STARTED`, and arms `retry_fip_timer`. VLAN responses populate `fnic->vlan_list`. On VLAN timeout, `fnic_vlan_discovery_timeout()` selects a VLAN, programs it with `fnic->set_vlan()`, marks it sent, increments solicitation count, and calls `fnic_fcoe_start_fcf_discovery()`.

FCF discovery sends a solicitation and waits for advertisements. `fnic_fcoe_fip_discovery_resp()` chooses the available FCF with the best priority. When the FCF discovery timer expires, `fnic_work_on_fip_timer()` starts FIP FLOGI if an FCF was selected, otherwise restarts VLAN discovery. Successful FIP FLOGI records the assigned MAC and FCID, registers the port, transitions FIP to complete and iport to fabric discovery, starts FDLS with `fnic_fdls_disc_start()`, and arms ENode/VN keep-alive timers when FKA is enabled.

Unsolicited advertisements from the selected FCF refresh FCS keep-alive monitoring and may adjust FKA periods. ENode and VN timers periodically send keep-alives while FIP FLOGI is complete. FCS keep-alive timeout and CVL both clean up FIP state, run FDLS link-down handling, set FIP/link state appropriately, and restart VLAN discovery.

## Dependencies

- Includes `fnic.h`, `fip.h`, and `<linux/etherdevice.h>`.
- Uses FDLS helpers from the listed FDLS code: `fdls_alloc_frame()`, `fdls_alloc_oxid()`, `fdls_free_oxid()`, `fdls_schedule_oxid_free()`, `fnic_fdls_validate_and_get_frame_type()`, `fnic_fdls_register_portid()`, `fnic_fdls_disc_start()`, and `fnic_fdls_link_down()`.
- Uses frame send functions `fnic_send_fip_frame()` and vNIC address programming through `vnic_dev_add_addr()`/`vnic_dev_del_addr()`.
- Relies on `fnic->retry_fip_timer`, `fcs_ka_timer`, `enode_ka_timer`, `vn_ka_timer`, `vlans_lock`, `fnic_lock`, and `fnic_fip_queue`.

## Integration Points

FIP is the discovery front end when `iport->usefip` is true. It selects VLAN/FCF, obtains the FPMA and FCID, registers firmware state, and then hands control to FDLS fabric and target discovery. CVL and keep-alive loss integrate with FDLS link-down cleanup and reset coordination. FIP also updates statistics in `fnic->fnic_stats.vlan_stats`.

## Risks

- Descriptor parsing uses descriptor-list lengths and pointer arithmetic; malformed FIP frames can expose boundary mistakes if lengths are not validated before dereference.
- `FCOE_CTLR_MAX_SOL` is compared to `vlan->sol_count`, but the constant is in milliseconds-like form from the header; retry semantics should be reviewed if behavior is surprising.
- Timer work uses `fnic->fip_timer_work` for both FIP discovery and FCS keep-alive timeout work, so reinitialization ordering matters.
- CVL handling temporarily drops `fnic_lock` while waiting for reset completion; state can change underneath and is guarded by retry count.
- FIP FLOGI response handling depends on FDLS frame validation and exact FIP descriptor lengths.

## Test/Build Signals

- Build signals include successful compilation against `fip.h`, `fdls_fc.h`, and `fnic.h`.
- Runtime validation should cover VLAN response parsing, no-VLAN retry, FCF advertisement selection, FIP FLOGI accept/reject, FLOGI timeout retry exhaustion, unsolicited advertisement keep-alive refresh, ENode/VN keep-alive transmission, CVL recovery, and FCS keep-alive timeout recovery.
- Useful logs come from `FNIC_FIP_DBG` and counters under `fnic_stats.vlan_stats`.
