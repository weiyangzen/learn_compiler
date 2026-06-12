# Research: sources/linux/net/netfilter/ipvs/ip_vs_ftp.c

## Purpose
`ip_vs_ftp.c` implements the IPVS FTP application helper. It inspects FTP control connections, detects active and passive data-channel commands or responses, creates related IPVS connection entries for FTP data flows, and rewrites passive-mode server responses through conntrack/NAT so clients connect to the virtual service address and port.

## Important APIs and Data Structures
- The `ports` module parameter selects FTP control ports to register, defaulting to 21, with up to `IP_VS_APP_MAX_PORTS` entries.
- `ip_vs_ftp_data_ptr()` locates TCP payload after the IPVS-normalized network header and TCP header.
- `ip_vs_ftp_init_conn()` marks FTP control connections with `IP_VS_CONN_F_NFCT` so conntrack is available for command-channel mangling.
- `ip_vs_ftp_get_addrport()` parses classic `PORT`/`227` IPv4 comma-separated address-port tuples and extended `EPRT`/`EPSV` delimiter-based address-port formats.
- `ip_vs_ftp_in()` inspects client-to-server control packets for `PASV`, `EPSV`, `PORT`, and `EPRT` commands and creates active FTP data connections when client address/port are supplied.
- `ip_vs_ftp_out()` inspects server-to-client control packets for `227` PASV and `229` EPSV responses, creates passive FTP data connections, rewrites the control payload to the virtual address/port, and installs conntrack expectations.
- `ip_vs_ftp` is the `struct ip_vs_app` registered for TCP FTP control traffic.
- `ip_vs_ftp_ops`, `__ip_vs_ftp_init()`, and `__ip_vs_ftp_exit()` register and unregister the app per network namespace.

## Control Flow
At module load, the helper registers a pernet subsystem. For each namespace, `__ip_vs_ftp_init()` registers the FTP app and then registers an app incarnation for every configured control port. Module exit sets `exiting_module`, unregisters the pernet subsystem, and per-namespace exit unregisters the app.

For each FTP control connection, `ip_vs_ftp_init_conn()` enables conntrack integration. In the inbound direction, `ip_vs_ftp_in()` only acts on established TCP control sessions with writable skb data. It first scans for passive-mode requests (`PASV` or valid `EPSV`) and records the pending mode in `cp->app_data`. If it sees active-mode `PORT` or `EPRT`, it parses the client data endpoint, looks up or creates a related connection using the virtual service port minus one and destination port minus one, attaches the control connection as controller, moves the data connection to TCP listen state, and returns success.

In the outbound direction, `ip_vs_ftp_out()` only acts when `cp->app_data` says a previous client command requested PASV or EPSV. It parses the server response, looks up or creates the passive data connection, attaches it to the control connection, builds replacement text with the virtual address/port for PASV or only the virtual port for EPSV, uses `nf_nat_mangle_tcp_packet()` to rewrite the payload, installs an IPVS conntrack expectation with `ip_vs_nfct_expect_related()`, resets the helper mode to active, moves the data connection to listen state, and releases its reference.

## Dependencies
The helper depends on IPVS application registration, IPVS connection creation/lookup/control APIs, TCP state helpers such as `ip_vs_tcp_conn_listen()`, conntrack and NAT helpers (`nf_ct_get()`, `nf_nat_mangle_tcp_packet()`), FTP command parsing, `in4_pton()` and `in6_pton()`, writable skb linearization, checksum state, module parameters, and optional IPv6 support for EPRT/EPSV.

## Integration Points
`ip_vs_app.c` calls the app callbacks for matching TCP control flows. `ip_vs_core.c` and protocol handlers create the original control connection and later route the related data connection. `ip_vs_ctl.c` registers conntrack for NAT FTP services and counts FTP services specially for service lookup. `ip_vs_nfct.c` provides the expectation hook used after passive response mangling. The helper relies on scheduler-selected `cp->dest` so related data flows land on the same real server as the control connection.

## Risks
FTP parsing operates on application payload and must handle partial matches, missing delimiters, invalid address families, and short packets. `skb_ensure_writable(skb, skb->len)` can fail under memory pressure and causes packet drop for mangling-required paths. Passive response rewriting intentionally leaves `diff` unset to avoid double sequence adjustment, so conntrack/NAT behavior must stay aligned. Active FTP assumes the related data port is control port minus one, matching traditional FTP but not every deployment. IPv6 support exists for extended formats only; classic PASV/PORT paths are IPv4-specific. The `exiting_module` guard means namespace exit behavior differs during module unload versus ordinary netns teardown.

## Test and Build Signals
Build with IPVS app support, conntrack/NAT support, and with and without `CONFIG_IP_VS_IPV6`. Runtime tests should cover default and custom `ports`, NAT FTP control sessions, PASV and EPSV response rewriting, PORT and EPRT active data setup, malformed or partial FTP commands, established-state gating, checksum handling after NAT mangling, related conntrack expectation creation, data connection affinity to the control connection's real server, and namespace/module cleanup.
