# Research: sources/linux/net/netfilter/nf_conntrack_irc.c

## Purpose
`nf_conntrack_irc.c` implements the IRC DCC conntrack helper. It scans client-to-server IRC `PRIVMSG` payloads for DCC commands, validates the advertised address and port, and creates TCP expectations for related DCC data channels. If NAT is active and an IRC NAT hook is registered, it delegates payload rewriting and expectation setup to that hook.

## Important APIs/Data Structures
- Module parameters: `ports[]`, `ports_c`, `max_dcc_channels`, and `dcc_timeout` configure helper ports and expectation policy.
- `dccprotos[]` lists supported DCC command prefixes: `SEND`, `CHAT`, `MOVE`, `TSEND`, and `SCHAT`.
- `irc_buffer` is a shared packet-copy buffer protected by `irc_buffer_lock`.
- `nf_nat_irc_hook` is an exported RCU hook for NAT-specific DCC payload rewriting.
- `parse_dcc()` extracts the numeric IPv4 address, port, and text span of the address from a DCC command.
- `help()` is the packet inspection callback registered for each configured IRC server port.
- `irc[]` is the helper array, and `irc_exp_policy` bounds DCC expectations by `max_dcc_channels` and `dcc_timeout`.

## Control Flow
- Module init validates `max_dcc_channels`, allocates `irc_buffer`, defaults to `IRC_PORT` when no ports are configured, initializes one helper per port with `nf_ct_helper_init()`, and registers them as a batch.
- `help()` ignores server-to-client direction, non-established flows, packets without full TCP headers, and packets without payload.
- It copies up to `MAX_SEARCH_SIZE` payload bytes into the shared buffer under the spinlock, skips leading whitespace, requires `PRIVMSG`, scans for the CTCP marker `:\001DCC `, and matches one of the known DCC command prefixes.
- For a parsed DCC command, it validates that the advertised IPv4 address is either the client's original source address or the NAT external destination-side address and that the port is nonzero.
- It allocates a TCP expectation toward the reply tuple destination address and advertised port. With NAT active it calls `nf_nat_irc_hook`; otherwise it calls `nf_ct_expect_related()`.
- Module exit unregisters all IRC helpers and frees `irc_buffer`.

## Dependencies
- Conntrack helper and expectation infrastructure.
- IPv4/TCP packet access via skb header helpers and `ip_hdr()`.
- External IRC NAT implementation through the exported `nf_nat_irc_hook`.
- `nf_ct_helper_init()` and helper batch registration from the core helper registry.

## Integration Points
- Registers helper names `irc` or port-specific `irc-<id>` variants depending on configured ports.
- Exports `nf_nat_irc_hook` for a NAT module that can rewrite the DCC address text range identified by `addr_beg_p` and `addr_end_p`.
- Uses `nf_ct_helper_log()` to log expectation allocation or insertion failures before dropping.
- Adds expectations that allow related DCC TCP connections without making IRC itself understand the later DCC payload.

## Risks
- The parser is deliberately simple and only supports IPv4 numeric DCC addresses in client-to-server `PRIVMSG` payloads.
- It scans only the first `MAX_SEARCH_SIZE` payload bytes and does not handle DCC commands split across TCP segments.
- Shared buffer correctness depends on holding `irc_buffer_lock` through all parsing and NAT hook operations that use buffer offsets.
- The helper accepts only address values matching known tuple endpoints; forged DCC commands are warned and ignored, but parsing ambiguity can still affect NAT rewriting coverage.
- A NAT hook failure or expectation insertion failure drops the IRC packet, which can affect user-visible chat behavior.

## Test/Build Signals
- Init should reject `max_dcc_channels == 0` and values above `NF_CT_EXPECT_MAX_CNT`.
- Tests should load the helper with default and custom `ports`, send established IRC client payloads containing each supported DCC command, and confirm one TCP expectation with the configured timeout.
- Negative tests should cover server-to-client packets, non-`PRIVMSG` payloads, malformed DCC commands, zero ports, forged addresses, and split commands.
- NAT tests should verify the NAT hook receives correct payload offsets and that rewritten DCC commands still create matching expectations.
