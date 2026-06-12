# Research: sources/linux/drivers/scsi/elx/libefc/efc_device.h

## Purpose
Declares the remote device node state-machine interface implemented in `efc_device.c`. It exposes state handlers and helper functions used by node, domain, and fabric logic to initialize, authenticate, attach, and shut down ordinary FC devices.

## Important APIs/Data Structures
- `efc_node_init_device` starts a node in device discovery/login mode.
- `efc_process_prli_payload` decodes remote initiator/target capabilities from PRLI payloads.
- `efc_d_send_prli_rsp` handles backend session-registration coordination before PRLI LS_ACC.
- `efc_send_ls_acc_after_attach` records delayed PLOGI/PRLI accept context.
- Declares all `__efc_d_*` state handlers used with `efc_node_transition`.

## Control Flow
The exported state handlers are entered through `efc_node_transition`. The normal progression is init, PLOGI handling, optional domain/topology wait, node attach wait, logged-in PRLI exchange, device ready, and eventual shutdown/gone handling. The header itself only exposes the state graph entry points.

## Dependencies
Requires `struct efc_node`, `struct efc_sm_ctx`, `enum efc_sm_event`, `struct fc_frame_header`, and `enum efc_node_send_ls_acc` from the surrounding libefc headers. It is included by `efc.h`, making the device state machine available to fabric and node code.

## Integration Points
`efc_node.c` calls `efc_node_init_device` for newly discovered nodes and inbound frame-created nodes. `efc_domain.c` uses `__efc_d_wait_loop` for loop topology nodes. `efc_fabric.c` transitions P2P remote nodes into device login states after fabric-specific setup.

## Risks
Because state handlers are externally visible, incorrect transitions from other files can bypass expected setup such as saved service parameters or delayed LS_ACC fields. Prototype drift between this header and `efc_device.c` would break all state-machine users.

## Test/Build Signals
Build coverage should ensure every declared state has a definition and every transition target is declared. Runtime state-trace logs from `node_sm_trace` are useful for checking the expected device login and shutdown sequences.
