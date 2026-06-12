# Research: sources/linux/net/bridge/br_stp_bpdu.c

## Purpose

`br_stp_bpdu.c` handles the wire-format side of bridge STP. It constructs and transmits configuration and topology-change-notification BPDUs over LLC, and it parses received STP BPDUs from the LLC STP protocol hook into bridge-internal `struct br_config_bpdu` objects.

## Important APIs/Data Structures

Exported functions are `br_send_config_bpdu()`, `br_send_tcn_bpdu()`, and `br_stp_rcv()`. Important local helpers are `br_send_bpdu()`, `br_send_bpdu_finish()`, `br_set_ticks()`, and `br_get_ticks()`. The file uses `STP_HZ = 256` for 802.1D timer encoding and `LLC_RESERVE` for LLC header reservation.

The in-kernel BPDU representation is `struct br_config_bpdu`; on-wire fields are manually placed into fixed byte arrays rather than mapped by a packed struct.

## Control Flow

Transmit starts in `br_send_config_bpdu()` or `br_send_tcn_bpdu()`, both of which return immediately unless kernel STP is active. Configuration BPDUs populate a 35-byte buffer with protocol/version fields, type, topology flags, root ID, root path cost, bridge ID, port ID, and encoded timers. TCN BPDUs populate a 4-byte buffer. Both call `br_send_bpdu()`, which allocates an skb, attaches LLC and MAC headers, targets the bridge group address, and sends through the bridge local-out netfilter hook before `dev_queue_xmit()`.

Receive starts in `br_stp_rcv()` from LLC with RCU read lock but without the bridge lock. The function verifies minimum length, STP protocol/version bytes, bridge port lookup, active kernel STP, bridge device up, port not disabled, correct destination group address, and BPDU guard. BPDU guard disables the port. Config BPDUs are length-checked, decoded into `struct br_config_bpdu`, rejected if message age exceeds max age, and passed to `br_received_config_bpdu()`. TCN BPDUs are passed to `br_received_tcn_bpdu()`. The skb is always freed on exit.

## Dependencies

The file depends on LLC, STP protocol registration infrastructure, netfilter bridge hooks, Ethernet helpers, skb allocation, unaligned big-endian helpers, `br_private.h`, and `br_private_stp.h`. It relies on `br_stp.c` for semantic processing after decode and on the bridge lock for synchronized receive-side STP mutations.

## Integration Points

`br_stp.c` calls the send functions when generating config or TCN BPDUs. The LLC STP receive path calls `br_stp_rcv()`. Netfilter can observe or modify locally generated BPDUs through `NF_BR_LOCAL_OUT`. BPDU guard integrates with `br_stp_disable_port()` to force a guarded port down when it receives a BPDU.

## Risks

Manual byte encoding/decoding must stay exactly aligned with the 802.1D format. Timer conversion between jiffies and 1/256-second STP ticks can round, so message-age comparisons and increments must remain conservative. Receive filtering is security-relevant: accepting BPDUs for the wrong group address or while STP is disabled would disturb bridge state. BPDU guard disables a port under the bridge lock, so callers must preserve locking assumptions.

## Test/Build Signals

Runtime tests should verify emitted config and TCN BPDUs with packet capture, including topology-change flags and timer fields. Receive tests should inject valid and invalid config BPDUs, TCN BPDUs, wrong destination addresses, too-short frames, message-age greater than max-age, and BPDU-guard frames. Build coverage needs bridge, LLC, and bridge netfilter-hook configurations.

