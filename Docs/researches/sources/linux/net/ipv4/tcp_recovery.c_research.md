# Research: sources/linux/net/ipv4/tcp_recovery.c

## Purpose

`tcp_recovery.c` implements TCP loss-marking helpers for RACK and NewReno. RACK uses packet send times and later delivered packets to detect losses with a reordering window, while the NewReno helper marks the next unacknowledged packet lost for non-SACK recovery.

## Important APIs/Data Structures

- `tcp_rack_reo_wnd()` computes the RACK reordering window from recovery state, dupthresh state, `reord_seen`, `rack.reo_wnd_steps`, `tcp_min_rtt()`, and `srtt_us`.
- `tcp_rack_skb_timeout()` returns remaining time before a candidate SKB can be declared lost.
- `tcp_rack_mark_lost()` scans the time-sorted sent queue when RACK advanced and arms `ICSK_TIME_REO_TIMEOUT` if more reordering wait is needed.
- `tcp_rack_reo_timeout()` handles the reordering timeout, enters recovery if needed, and retransmits lost packets.
- `tcp_newreno_mark_lost()` marks the retransmit-queue head lost for dupack-triggered or partial-ACK NewReno recovery.

## Control Flow

RACK starts with `tcp_rack_mark_lost()`. If `tp->rack.advanced` is not set, no scan is done. Otherwise it clears the flag, calls `tcp_rack_detect_loss()`, and if any packet needs more wait time it converts the timeout to jiffies and arms the reordering timer.

`tcp_rack_detect_loss()` walks `tp->tsorted_sent_queue` in send-time order. It skips lost packets that have not been retransmitted, stops once packets are not older than the latest RACK-delivered point, and either marks expired packets lost or records the maximum remaining timeout.

When the reordering timer fires, `tcp_rack_reo_timeout()` rescans, compares inflight packet counts, enters recovery and updates cwnd if the scan newly reduced inflight data, transmits from the retransmit queue, and rearms RTO unless a retransmit timer is already pending.

For non-SACK connections, `tcp_newreno_mark_lost()` uses dupthresh before recovery and advancing `snd_una` during recovery. It fragments a multi-segment retransmit-queue head down to one MSS when needed, then marks the head lost.

## Dependencies

The file depends on TCP core helpers and state from `<net/tcp.h>`, including retransmit queue access, timestamp comparisons, SACK/loss flags, congestion states, recovery entry, cwnd reduction, retransmit queue transmission, RTO rearming, and sysctl `tcp_recovery` flags.

## Integration Points

- Called from TCP ACK/loss processing when RACK state advances or when NewReno loss detection is needed.
- `tcp_timer.c` dispatches `ICSK_TIME_REO_TIMEOUT` to `tcp_rack_reo_timeout()`.
- `tcp_output.c` consumes the lost markings through `tcp_xmit_retransmit_queue()`.
- Congestion-control callbacks observe recovery entry and cwnd changes triggered by these helpers.

## Risks

- RACK correctness depends on timestamp monotonicity and accurate `tsorted_sent_queue` maintenance by transmit and ACK paths.
- Too-small reordering windows can cause spurious loss marking; too-large windows delay recovery.
- NewReno fragmentation must preserve sequence and retransmit accounting when splitting a multi-segment SKB.
- The RACK scan mutates list membership for lost packets; stale anchors or missed deletions would corrupt future scans.

## Test/Build Signals

- Build requires TCP core symbols used by RACK and NewReno.
- Runtime signals include recovery state transitions, retransmit queue activity, RACK reordering timers, and lost-packet counters.
- Tests should cover no-reordering aggressive loss marking, DSACK/reordering window growth, reordering timeout expiry, SACK and non-SACK recovery, and multi-segment SKB fragmentation in NewReno.
