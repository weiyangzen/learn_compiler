# Research: sources/linux/drivers/s390/net/ctcm_mpc.h

## Purpose

`ctcm_mpc.h` defines the CTC-MPC protocol interface and wire-format structures used by the CTCM driver. It documents the exported MPC open/connect/disconnect/flow-control APIs and describes XID2, TH, sweep, PDU, QLLC, and MPC group state.

## Important APIs and Data Structures

The exported interface is `ctc_mpc_alloc_channel()`, `ctc_mpc_establish_connectivity()`, `ctc_mpc_dealloc_ch()`, and `ctc_mpc_flow_control()`. Cross-file helpers include `mpc_group_ready()`, `mpc_channel_action()`, `mpc_action_send_discontact()`, `mpc_action_discontact()`, and `ctcmpc_bh()`.

Important packed protocol structures are `struct xid2`, `struct th_header`, `struct th_addon`, `struct th_sweep`, `struct pdu`, and `struct qllc`. `struct mpcg_info` is a transient carrier for received control data. `struct mpc_group` stores group-level negotiation counters, active channel counts, callbacks, XID buffers, sweep counters, flow-control state, timers, tasklets, and the group FSM.

## Control Flow

The header does not execute control flow, but it defines the objects used by `ctcm_mpc.c` to perform passive and active open, XID exchange, sweep, discontact, data transfer, and flow-control transitions. TH/PDU flags declared here drive receive unpacking and transmit header construction.

## Dependencies

This header depends on Linux interrupt and SKB types plus the local `fsm.h`. It has forward-style dependencies on `struct channel`, which is defined in `ctcm_main.h`; the two headers are mutually connected in the CTCM subsystem.

## Integration Points

`ctcm_main.h` embeds MPC-only fields in `struct channel` and `struct ctcm_priv` using structures from this header. `ctcm_main.c` uses constants like `TH_HEADER_LENGTH`, `PDU_HEADER_LENGTH`, and `MPC_BUFSIZE_DEFAULT` for netdev setup and transmit. `ctcm_fsms.c` calls the helper prototypes declared here during MPC channel and device transitions.

## Risks

Most protocol structures are packed and represent on-channel formats, so field order, sizes, and length macros must remain stable. `struct mpc_group` is shared across tasklet, timer, IRQ-driven, and external API paths; adding fields without clear initialization in `ctcmpc_init_mpc_group()` risks stale state. Callback pointers and retry counters are part of the ABI-like external MPC behavior.

## Test and Build Signals

Compile-time signals include consistent structure sizes and successful use from all CTCM files. Runtime signals include correct XID2 lengths, valid TH/PDU parsing, expected `group_max_buflen` negotiation, and no invalid group FSM event logs during active/passive connect tests.
