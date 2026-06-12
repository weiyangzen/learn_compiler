# Research: sources/linux/drivers/s390/net/ctcm_fsms.c

## Purpose

`ctcm_fsms.c` implements the finite-state-machine action functions and transition tables used by the s390 CTCM network driver. It covers the base CTC channel state machine, the expanded CTC-MPC channel state machine, and the per-network-device state machine that coordinates read/write channel bring-up and shutdown.

## Important APIs and Data Structures

The file exports the state/event name arrays `dev_state_names`, `dev_event_names`, `ctc_ch_event_names`, and `ctc_ch_state_names`, plus the transition tables `ch_fsm`, `ctcmpc_ch_fsm`, and `dev_fsm` with their lengths. Public helper functions include `ctcm_ccw_check_rc()`, `ctcm_purge_skb_queue()`, `ctcm_chx_txidle()`, and `ctcmpc_chx_rxidle()`.

The main data structures are `struct channel` and `struct ctcm_priv` from `ctcm_main.h`, `fsm_instance` and `fsm_node` from `fsm.h`, and MPC helper state in `struct mpc_group`. The file uses kernel `sk_buff` queues for pending transmit, receive, sweep, and I/O buffers.

## Control Flow

Channel startup begins when `dev_action_start()` sends `CTC_EVENT_START` to both read and write channel FSMs. Channel actions halt any stale I/O, set extended mode, perform first read/write handshakes, and transition to `CTC_STATE_RXIDLE` or `CTC_STATE_TXIDLE`; the channel action then reports `DEV_EVENT_RXUP` or `DEV_EVENT_TXUP` to the device FSM.

Receive-side actions validate block sizes, unpack base CTC packets through `ctcm_unpack_skb()`, or for MPC paths queue and process TH/PDU/XID data through `ctcmpc_bh()` and `ctcmpc_unpack_skb()`. Transmit completion actions free queued SKBs, update statistics, start chained writes when the collect queue is nonempty, or move back to `TXIDLE`.

Errors are converted into FSM events by `ctcm_ccw_check_rc()` and later handled by setup-error, retry, fail, or fatal-error actions. Device-level actions move through start-wait, running, stop-wait, and stopped states, and MPC devices additionally call `mpc_channel_action()` as channels join or leave the MPC group.

## Dependencies

This file depends on the generic FSM helper in `fsm.c` and `fsm.h`, CTCM structures and constants from `ctcm_main.h`, and MPC protocol helpers declared in `ctcm_mpc.h`. It also depends on s390 channel I/O APIs such as `ccw_device_start()`, `ccw_device_halt()`, `get_ccwdev_lock()`, and normalized CDA/IDAL helpers.

## Integration Points

`ctcm_main.c` creates per-channel FSM instances from `ch_fsm` or `ctcmpc_ch_fsm`, creates per-device FSM instances from `dev_fsm`, and dispatches IRQ-derived events into these FSMs. `ctcm_mpc.c` consumes the MPC channel notifications and group events emitted here. Network statistics and queue wakeups are integrated through `struct net_device`, `netif_wake_queue()`, and `ctcm_clear_busy_do()`.

## Risks

The FSM is sensitive to event ordering from IRQ context, timers, and tasklets. Several actions conditionally lock around CCW operations depending on whether an event came from a timer path, which is explicitly called out as hard for static analysis. SKB ownership uses manual refcount adjustments and mixed `dev_kfree_skb_irq()`/`dev_kfree_skb_any()` paths, so queue purge or retry changes can introduce leaks or double frees. MPC state expansion reuses many base CTC actions, making invalid state/event combinations a regression risk.

## Test and Build Signals

Useful build signals are successful compilation of the CTCM module and absence of sparse or lockdep warnings around conditional locking paths. Runtime signals include successful interface open/close, both channels reaching `RXIDLE`/`TXIDLE`, the device FSM reaching `DEV_STATE_RUNNING`, clean recovery from `CTC_EVENT_TIMER`, and no growing TX collect queue after IRQ completions.
