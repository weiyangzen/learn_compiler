# Research: sources/linux/net/ipv6/syncookies.c

## Purpose

`syncookies.c` implements IPv6 TCP SYN cookie generation and validation. It encodes an MSS index and time counter into a cookie protected by siphash over IPv6 addresses and TCP ports, reconstructs request sockets from valid ACKs, and integrates syncookie-created sockets with IPv6 routing, options, security, and TCP-AO.

## Important APIs/Data Structures

- `syncookie6_secret[2]` holds lazily initialized siphash keys for IPv6 syncookies.
- `msstab[]` is the sorted IPv6 MSS table used to encode the selected MSS index.
- `cookie_hash()`, `secure_tcp_syn_cookie()`, and `check_tcp_syn_cookie()` generate and verify cookie values.
- `__cookie_v6_init_sequence()` and `cookie_v6_init_sequence()` create SYN-ACK initial sequence numbers.
- `__cookie_v6_check()` validates an ACK cookie and returns the decoded MSS or zero.
- `cookie_tcp_check()` allocates a request socket from a valid cookie and decodes timestamp cookie state.
- `cookie_v6_check()` completes full syncookie validation, request setup, route lookup, window clamp selection, and child socket creation.

## Control Flow

SYN handling calls `__cookie_v6_init_sequence()` with the incoming IPv6 and TCP headers plus an MSS pointer. The function selects the largest supported MSS table entry not exceeding the caller's MSS, stores that table value back through `mssp`, and returns a secure cookie based on addresses, ports, peer sequence, current cookie time, and the MSS index.

ACK validation starts in `cookie_v6_check()`, which first requires syncookies to be enabled and the segment to be an ACK that is not RST. If BPF cookie support accepts the skb, BPF supplies the request; otherwise `cookie_tcp_check()` rejects requests when the SYN queue has not recently overflowed, validates the cookie with `__cookie_v6_check()`, parses TCP options, decodes timestamp-cookie data after subtracting the secure IPv6 timestamp offset, and allocates a TCPv6 request socket.

After request allocation, `cookie_v6_check()` fills IPv6 local and remote request addresses, runs `security_inet_conn_request()`, preserves accepted packet options when requested, sets an input interface for link-local peers, synchronizes TCP-AO state for syncookies, performs an IPv6 route lookup with a `flowi6`, computes window clamp limits from route metrics and receive buffer policy, and then continues into normal TCP child creation.

## Dependencies

The file depends on siphash, kernel random initialization, secure TCPv6 sequence/timestamp offsets, TCP option parsing, TCP cookie helpers, IPv6 headers, IPv6 route lookup, security hooks, request sockets, syncookie sysctl state, TCP-AO syncookie support, and per-network statistics.

## Integration Points

TCPv6 request handling references `cookie_v6_init_sequence()` and `cookie_v6_check()` through `tcp_request_sock_ipv6_ops` and `tcp_v6_cookie_check()` in `tcp_ipv6.c`. The exported `__cookie_v6_init_sequence()` and `__cookie_v6_check()` support lower-level callers such as syncookie helpers. Successfully validated cookies rejoin the ordinary IPv6 TCP accept path through request socket allocation and route-derived child state.

## Risks

Cookie validity depends on correct address/port ordering and peer sequence arithmetic. MSS table changes must preserve sorted order and the encoded index range. Timestamp cookie decoding must apply the same secure offset as generation. Reconstructing request state from an ACK lacks full SYN queue context, so option preservation, link-local interface handling, security hooks, and route lookup must be correct. Failed validation must update stats and avoid creating partially initialized request sockets.

## Test/Build Signals

Build under `CONFIG_SYN_COOKIES` users such as TCPv6. Runtime signals include SYN flood overflow leading to `LINUX_MIB_SYNCOOKIESSENT`, successful ACK reconstruction incrementing `LINUX_MIB_SYNCOOKIESRECV`, invalid ACKs incrementing `LINUX_MIB_SYNCOOKIESFAILED`, timestamp-cookie option preservation, link-local peer handling with interface selection, TCP-AO syncookie paths, and route lookup failures producing drops rather than accepted sockets.
