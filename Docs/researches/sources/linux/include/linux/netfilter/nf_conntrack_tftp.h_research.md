# Research: sources/linux/include/linux/netfilter/nf_conntrack_tftp.h

## Purpose
Defines TFTP conntrack helper constants and the optional NAT hook for expected TFTP data flows.

## Important APIs/Data Structures
`TFTP_PORT` is 69. `tftphdr` contains the TFTP opcode. Opcode constants cover read, write, data, ack, and error messages. `nf_nat_tftp_hook_fn` is the NAT callback signature receiving the skb, conntrack info, and expectation. `nf_nat_tftp_hook` is the RCU global hook pointer.

## Control Flow
The helper parses initial RRQ/WRQ packets, creates an expectation for the negotiated transfer flow, and invokes the NAT hook when address/port rewriting is necessary. The header provides declarations only.

## Dependencies
Depends on netfilter core types, `sk_buff`, kernel integer types, and conntrack expectations.

## Integration Points
Integrates UDP TFTP control traffic with conntrack expectation and NAT modules.

## Risks
TFTP uses dynamically selected transfer ports after the initial request; failing to install the right expectation breaks transfers. Opcode parsing must handle short packets and NAT hook access must follow RCU rules.

## Test/Build Signals
Builds with TFTP conntrack/NAT helpers. Tests should include read and write transfers through NAT, error packets, unexpected opcodes, and missing NAT module behavior.
