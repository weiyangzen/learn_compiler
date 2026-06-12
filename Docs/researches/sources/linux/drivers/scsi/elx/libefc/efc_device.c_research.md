# Research: sources/linux/drivers/scsi/elx/libefc/efc_device.c

## Purpose
Implements the remote device node state machine for normal FC login, process login, readiness, shutdown, rediscovery, and explicit/implicit logout handling. It is the core behavior for non-fabric remote N_Port devices.

## Important APIs/Data Structures
- Public helpers: `efc_node_init_device`, `efc_process_prli_payload`, `efc_d_send_prli_rsp`, and `efc_send_ls_acc_after_attach`.
- Main states include `__efc_d_init`, `__efc_d_wait_plogi_rsp`, `__efc_d_wait_plogi_rsp_recvd_prli`, `__efc_d_wait_domain_attach`, `__efc_d_wait_topology_notify`, `__efc_d_wait_node_attach`, `__efc_d_port_logged_in`, `__efc_d_device_ready`, `__efc_d_device_gone`, `__efc_d_wait_adisc_rsp`, and shutdown wait states.
- Uses `struct efc_node` flags such as `init`, `targ`, `attached`, `fcp_enabled`, `send_ls_acc`, `shutdown_reason`, and ELS request/completion counters.

## Control Flow
`efc_node_init_device` enters `__efc_d_init`, optionally sending PLOGI for initiator-capable ports when the domain is attached. Inbound PLOGI saves service parameters, defers LS_ACC until after hardware node attach, and may wait for domain attach or topology notification. PLOGI response or received PRLI leads to `efc_node_attach`; attach completion sends delayed PLOGI/PRLI accepts or enters logged-in state.

`__efc_d_port_logged_in` exchanges PRLI, calls backend SCSI registration through `tt.scsi_new_node`, and transitions to `__efc_d_device_ready` once session registration or PRLI response succeeds. Ready state enables FCP, handles late PLOGI/PRLI/PRLO/LOGO/ADISC, and reacts to name-server missing events by entering `__efc_d_device_gone`. Shutdown states disable ELS allocation, call backend delete callbacks, detach hardware nodes, wait for ELS and active IO quiescence, and finally free or reinitialize the node based on logout reason.

## Dependencies
Depends on node helpers in `efc_node.c`, ELS builders in `efc_els.c`, fabric topology helpers in `efc_fabric.c`, command wrappers in `efc_cmds.c`, FC ELS/FCP structures, and backend SCSI callbacks in `struct libefc_function_template`.

## Integration Points
Fabric and domain dispatch paths create nodes and enter this state machine for regular devices. Name-server discovery in `efc_fabric.c` posts `EFC_EVT_NODE_MISSING` and `EFC_EVT_NODE_REFOUND` to these states. ELS completion callbacks in `efc_els.c` post request/completion events that drive login progress.

## Risks
The state machine is sensitive to out-of-order ELS completions and received frames; it explicitly handles PRLI arriving before PLOGI completion. Delayed LS_ACC state in `node->send_ls_acc` must be cleared exactly once. Backend SCSI callbacks may complete synchronously or asynchronously, so delete and session registration states must handle both. The source snapshot shows duplicated fragments in several handlers, which would be build or review signals.

## Test/Build Signals
Compile should validate all state prototypes and helper calls. Behavioral tests should cover initiator-only, target-only, and I+T combinations; inbound PLOGI before domain attach; PRLI-before-PLOGI-response; LOGO handling; ADISC refound; SCSI callback synchronous/asynchronous completions; and shutdown with outstanding ELS or active IO.
