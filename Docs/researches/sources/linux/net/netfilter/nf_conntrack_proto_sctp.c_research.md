# Research: sources/linux/net/netfilter/nf_conntrack_proto_sctp.c

## Purpose
This file implements SCTP conntrack state tracking. It validates SCTP packets and chunks, enforces verification-tag rules, tracks association state transitions, records vtags, handles heartbeat vtag recovery, refreshes state-specific timeouts, and exposes protocol info through netlink/procfs.

## Important APIs/Data Structures
- `sctp_conntracks[2][11][SCTP_CONNTRACK_MAX]` is the direction/chunk/state transition table.
- `do_basic_checks()` validates chunk layout and records a bitmap of chunk types.
- `sctp_new()` initializes new conntracks and vtag state for INIT, HEARTBEAT, or out-of-the-blue shutdown ack cases.
- `nf_conntrack_sctp_packet()` is the main packet tracker.
- `struct nf_conn->proto.sctp` stores state, vtags, init flags, heartbeat failure flags, and last direction.
- `sctp_to_nlattr()` and `nlattr_to_sctp()` serialize/restore SCTP state and vtags.

## Control Flow
Packet handling first checks packet length and checksum, then walks all SCTP chunks. New conntracks reject out-of-the-blue abort, shutdown-complete, and cookie-ack chunks, then initialize vtags. Confirmed flows enforce general and chunk-specific verification-tag rules. Under `ct->lock`, each chunk advances state through `sctp_new_state()`, updates INIT/INIT_ACK vtags, handles heartbeat vtag mismatch recovery, and emits protocol-info/assured events on state changes.

After the loop, packets marked `ignore` are accepted without refreshing timeouts. Otherwise the state timeout array is selected from a conntrack timeout policy or per-net defaults and applied with accounting.

## Dependencies
Dependencies include SCTP headers and checksum computation, conntrack core, event cache, timeout support, spinlocks, logging, and optional procfs/netlink/cttimeout support.

## Integration Points
`nf_conntrack_proto.c` initializes SCTP per-net timeout state when `CONFIG_NF_CT_PROTO_SCTP` is enabled. Standalone sysctl maps SCTP timeout entries to per-net arrays. Netlink can create or update SCTP protocol info.

## Risks
Chunk validation and verification-tag handling are complex and security-sensitive. The file documents known TODOs around INIT direction assumptions and multihoming. Heartbeat vtag recovery accepts a narrow mismatch sequence, which needs regression coverage. Incorrect timeout array indexing would affect state expiry.

## Test/Build Signals
Tests should cover INIT/INIT_ACK/COOKIE_ECHO/COOKIE_ACK association setup, shutdown paths, aborts, stale INIT retransmits, bad CRC, zero-length or misordered chunks, heartbeat vtag recovery, netlink state restore, early-drop states, and sysctl/cttimeout policy conversion.
