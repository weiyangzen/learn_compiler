# Research: sources/linux/include/linux/netfilter/nf_conntrack_ftp.h

## Purpose
`nf_conntrack_ftp.h` defines shared state and NAT hook linkage for the FTP conntrack helper. It supports tracking FTP control-channel sequence positions and publishing an optional NAT callback for payload rewrites and expectation adjustment.

## Important APIs/Data Structures
- `FTP_PORT` is the default FTP control port, 21.
- `NF_CT_FTP_SEQ_PICKUP` marks sequence-tracking pickup behavior, useful for conntrack synchronization.
- `NUM_SEQ_TO_REMEMBER` is 2, limiting stored post-newline sequence positions per direction.
- `struct nf_ct_ftp_master` stores `seq_aft_nl` positions, per-direction counts, and per-direction flags for the master FTP control connection.
- `nf_nat_ftp_hook_fn` is the NAT callback signature for rewriting matched FTP commands/responses and preparing an expectation.
- `nf_nat_ftp_hook` is an RCU-protected global NAT hook pointer.

## Control Flow
The FTP conntrack helper parses the control stream, tracks command boundaries after newlines in `nf_ct_ftp_master`, and creates expectations for related data connections. When a parsed command or response needs NAT assistance, the helper calls the RCU-published `nf_nat_ftp_hook` with match offsets, lengths, protocol offset, FTP type, conntrack info, and expectation.

## Dependencies
The header depends on netfilter core, skbuff, kernel types, conntrack expectation definitions, FTP UAPI definitions, and conntrack tuple direction constants. `IP_CT_DIR_MAX` sizes per-direction arrays.

## Integration Points
It bridges the FTP conntrack helper and FTP NAT helper while keeping them separately loadable. The master state is attached to the conntrack helper area for the FTP control connection and is used by packet parsing and sequence adjustment code.

## Risks
FTP control streams are text-based and can span packets; incorrect sequence boundary tracking can miss commands or rewrite wrong bytes. NAT hooks must respect skb mutability and sequence adjustment. RCU hook access must be paired with safe module lifetime handling.

## Test/Build Signals
Build FTP conntrack with and without NAT. Tests should cover active and passive FTP, IPv4/IPv6 where supported, split commands across packets, NAT payload rewrite, conntrackd pickup behavior, and module unload while flows exist.
