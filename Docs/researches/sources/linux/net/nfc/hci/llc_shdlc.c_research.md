# Research: sources/linux/net/nfc/hci/llc_shdlc.c

## Purpose

`llc_shdlc.c` implements the SHDLC NFC HCI LLC engine. It provides link setup, I/S/U frame handling, sliding-window transmission, acknowledgements, retransmission, receive delivery to HCI, and failure reporting for controllers that require SHDLC below HCI.

## Important APIs and Data Structures

- `enum shdlc_state` tracks disconnected, connecting, negotiating, half-connected, and connected states.
- `struct llc_shdlc` stores callbacks, state mutex, timers, negotiated window/SREJ support, sequence numbers (`ns`, `nr`, `dnr`), receive/send/ack queues, work item, headroom/tailroom, and failure callback.
- Frame helpers include `llc_shdlc_send_s_frame()`, `llc_shdlc_send_u_frame()`, `llc_shdlc_rcv_i_frame()`, `llc_shdlc_rcv_s_frame()`, `llc_shdlc_rcv_u_frame()`, and `llc_shdlc_handle_send_queue()`.
- Engine callbacks are registered via `llc_shdlc_ops` and `nfc_llc_shdlc_register()`.

## Control Flow

Start calls `llc_shdlc_connect()`, which sets `SHDLC_CONNECTING`, schedules the state-machine worker, and sleeps until negotiation completes or fails. The worker sends `RSET`, waits for `UA` or peer negotiation, transitions to connected state, and then processes queued receive and send frames. I frames advance receive sequence state, forward payloads to HCI, and acknowledge remote frames. S frames process RR, REJ, and RNR. Timers schedule the worker for connect retry, delayed ack (T1), or retransmission (T2).

Transmit from HCI enqueues a payload on `send_q`; the worker adds SHDLC control bytes, respects the window and remote-not-ready state, sends through the lower driver, and tracks copies in `ack_pending_q`. T2 expiry requeues unacknowledged frames for retransmission.

## Dependencies

The engine depends on local `llc.h`, sk_buff queues, workqueues, timers, wait queues, mutexes, jiffies, and lower-driver callbacks supplied by HCI allocation.

## Integration Points

The LLC manager exposes this engine when `CONFIG_NFC_SHDLC` is enabled. `core.c` uses it through the generic LLC interface. The engine calls `rcv_to_hci()` with deframed HCI payloads and calls `llc_failure()` when hard link faults occur.

## Risks

Correctness depends on modulo-8 sequence comparisons, timer/work serialization under `state_mutex`, and preserving control bytes while moving sk_buffs between queues. Hard faults can be set from receive paths without taking the mutex. SREJ is negotiated but not supported. Stop sets disconnected and schedules cleanup asynchronously, so teardown ordering with queued work/timers is important.

## Test and Build Signals

Signals include successful build with `CONFIG_NFC_SHDLC`, connect negotiation with `RSET`/`UA`, I-frame delivery and RR acknowledgements, REJ-triggered retransmission, RNR flow control, T1/T2 timer behavior, clean deinit with timers shut down, and failure callback invocation on lower-link death.
