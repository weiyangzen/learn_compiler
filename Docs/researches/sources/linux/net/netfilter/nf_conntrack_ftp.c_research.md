# Research: sources/linux/net/netfilter/nf_conntrack_ftp.c

## Purpose
`nf_conntrack_ftp.c` implements the FTP conntrack helper. It parses FTP control traffic, detects active and passive data-channel announcements, creates related TCP expectations, and cooperates with NAT to rewrite FTP payloads when addresses or ports change.

## Important APIs/Data Structures
The helper array `ftp[MAX_PORTS * 2]` registers IPv4 and IPv6 TCP helpers for configured control ports, defaulting to port 21. `search[IP_CT_DIR_MAX][2]` describes recognized commands/replies: `PORT`, `EPRT`, `227` PASV replies, and `229` EPSV replies. Parser functions include `try_rfc959()`, `try_rfc1123()`, `try_eprt()`, and `try_epsv_response()`.

`struct nf_ct_ftp_master` helper data tracks sequence numbers after newlines and sequence-pickup flags. `ftp_exp_policy` allows one expected data connection with a five-minute timeout. `nf_nat_ftp_hook` is the exported RCU NAT hook.

## Control Flow
`help()` only processes established control traffic, linearizes the skb, reads the TCP header and payload, and serializes parsing with `nf_ftp_lock` because NAT sequence adjustment uses conntrack locks internally. It tracks whether parsing begins after a remembered newline sequence, tries each pattern for the packet direction, drops partial matches to preserve parser accuracy, and extracts the advertised address/port.

For a full match, the helper allocates an expectation, chooses the expected destination from the reverse tuple or from the command address in loose mode, initializes the expectation for TCP data traffic, and either calls the NAT hook or registers the expectation directly. If the packet ends in newline, it records the next sequence number so future command parsing starts at FTP line boundaries. Netlink-restored entries set sequence-pickup flags through `nf_ct_ftp_from_nlattr()`.

## Dependencies
The helper depends on TCP skb parsing, IPv4/IPv6 address parsing, conntrack helper data, expectations, event logging, NAT hook integration, spinlocks, module parameters, and sequence-adjustment interactions.

## Integration Points
Conntrack helper registration invokes this code for FTP control channels. Expectations are consumed by conntrack core for FTP data connections. NAT helpers use `nf_nat_ftp_hook` to mangle control payloads and register adjusted expectations. Userspace restore paths can seed helper data via the netlink attribute callback.

## Risks
FTP parsing is stateful and line-oriented; missing newline tracking can parse mid-stream bytes as commands. Partial matches are dropped, which is intentionally strict but visible to users. Loose mode can permit expectations to addresses different from the control peer, which has security implications. NAT sequence adjustment and helper parsing must avoid lock recursion. Payload rewriting can create MTU issues noted by comments in transmit paths.

## Test/Build Signals
Build coverage includes helper registration for configured ports and IPv4/IPv6. Runtime tests should cover PORT, PASV, EPRT, EPSV, multiline/fragmented control packets, partial command drops, loose versus strict address behavior, NAT and non-NAT expectations, sequence pickup after conntrack restore, helper unregister, and malformed number/address parsing.
