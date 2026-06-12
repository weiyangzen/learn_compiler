# Research: sources/linux/net/batman-adv/tp_meter.c

## Purpose

`tp_meter.c` implements the batman-adv throughput meter. It creates ICMP-based test sessions between mesh nodes, sends synthetic data with TCP-like congestion behavior, ACKs received data, reports results to userspace through netlink, and tears sessions down on completion, cancellation, inactivity, or errors.

## Important APIs/data structures

Public APIs are `batadv_tp_meter_init()`, `batadv_tp_start()`, `batadv_tp_stop()`, `batadv_tp_stop_all()`, and `batadv_tp_meter_recv()`. Important constants include default test length, advertised receiver window, receiver timeout, maximum RTO, first sequence number, and payload length.

The central state object is `struct batadv_tp_vars`, which stores role, peer MAC, session id, ICMP uid, refcount, sender progress, receiver progress, congestion window, slow-start threshold, RTO/SRTT/RTTVAR, timers, delayed finish work, waitqueue, completion, unacked out-of-order list, and prerandom offset. `struct batadv_tp_unacked` stores out-of-order receive gaps. Packets use `struct batadv_icmp_tp_packet`.

## Control flow

`batadv_tp_start()` validates mesh state, rejects an already active session to the same peer, enforces a maximum session count, initializes sender state, adds it to `bat_priv->tp_list`, schedules finish work, and starts a `kbatadv_tp_meter` kthread. The sender thread resolves the peer originator and primary interface, arms the RTO timer, then repeatedly waits for congestion-window space and sends ICMP TP messages via `batadv_send_skb_to_orig()`.

ACK handling in `batadv_tp_recv_ack()` finds the sender session, drops old ACKs, samples RTT into RTO, advances `last_acked`, updates the congestion window, and implements duplicate ACK fast retransmit/NewReno-style recovery. RTO expiry doubles the timeout, reduces the threshold, resets the congestion window, rewinds `last_sent`, wakes the sender, and eventually declares the destination unreachable.

Receive-side handling starts in `batadv_tp_meter_recv()`, which dispatches TP MSG and ACK subtypes. `batadv_tp_recv_msg()` creates a receiver session only on the first sequence number, stores out-of-order packets in sorted order, advances contiguous receive state, and sends ACKs with the echoed timestamp. Receiver inactivity is handled by a timer that detaches and releases the session.

`batadv_tp_stop()` shuts down one sender session. `batadv_tp_stop_all()` collects active sessions, cancels sender sessions with completion wait, detaches receiver sessions, shuts down timers, and synchronizes RCU.

## Dependencies

This file uses Linux kthreads, timers, delayed work, waitqueues, completions, atomics, krefs, RCU, skb allocation, random bytes, and jiffies. Internal dependencies are hard-interface lookup, logging, netlink notification, originator lookup, and send helpers.

## Integration points

`routing.c` hands ICMP TP packets to `batadv_tp_meter_recv()`. Userspace starts/stops tests through the netlink-facing functions and receives results via `batadv_netlink_tpmeter_notify()`. Packet transmission goes through `send.c`, so routing, fragmentation, and interface state still affect TP traffic. Mesh teardown must call `batadv_tp_stop_all()`.

## Risks

Session lifetime is concurrency-heavy: sender kthread, finish delayed work, RTO timer, receiver timer, netlink stop, and packet receive all share `tp_vars` through krefs and list membership. Sequence wraparound is intentional and must use batman sequence helpers. RTO and congestion-window math must avoid underflow and wrap. Receiver startup depends on seeing the first sequence number; losing it prevents session creation. The file consumes received skb data in `batadv_tp_meter_recv()`, so callers must treat the skb as gone.

## Test/build signals

Build signals include successful initialization with `__init` helpers and no timer/workqueue API mismatches. Runtime signals include netlink notifications for complete, cancel, already ongoing, too many sessions, memory error, and unreachable cases; increasing acknowledged bytes during a test; fast retransmit after duplicate ACKs; RTO recovery; receiver inactivity cleanup; and clean `batadv_tp_stop_all()` during mesh shutdown.
