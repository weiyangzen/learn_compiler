# Research: sources/linux/net/ipv4/syncookies.c

## Purpose

`syncookies.c` implements IPv4 TCP SYN-cookie generation, validation, and request reconstruction. It lets a TCP listener reply to SYNs without retaining normal request-queue state during overflow, then validates the final ACK and rebuilds enough `request_sock` state to create the child socket.

The file covers both the classic in-kernel cookie path and a BPF-assisted path when enabled. It encodes MSS in the cookie sequence number and encodes TCP options in timestamp bits when timestamps are available.

## Important APIs and Data Structures

- `syncookie_secret[2]`: lazily initialized SipHash keys used by `cookie_hash()` to protect cookie construction and validation.
- `COOKIEBITS` and `COOKIEMASK`: split a 32-bit cookie into an age/count component and a lower data/hash component.
- Timestamp option bits: `TS_OPT_WSCALE_MASK`, `TS_OPT_SACK`, `TS_OPT_ECN`, and `TSBITS` encode window scale, SACK, and ECN capability in the low timestamp bits.
- `msstab[]`: compact MSS table used to round and encode MSS values in cookies.
- Cookie generation/check helpers: `cookie_hash()`, `secure_tcp_syn_cookie()`, `check_tcp_syn_cookie()`, `__cookie_v4_init_sequence()`, `cookie_v4_init_sequence()`, and `__cookie_v4_check()`.
- Request reconstruction helpers: `cookie_tcp_reqsk_init()`, `cookie_tcp_reqsk_alloc()`, `cookie_tcp_check()`, optional `cookie_bpf_check()`, and `cookie_v4_check()`.
- Child socket creation helper: `tcp_get_cookie_sock()`, which calls the listener address-family `syn_recv_sock()` operation and queues the resulting child.
- Timestamp option decode API: `cookie_init_timestamp()` and `cookie_timestamp_decode()`.

## Control Flow

When a SYN is answered with a cookie, `__cookie_v4_init_sequence()` receives IPv4 and TCP headers plus an MSS pointer. It chooses the largest supported `msstab[]` entry not exceeding the requested MSS, writes that rounded MSS back to the caller, and returns `secure_tcp_syn_cookie()`. The secure cookie combines a hash over addresses/ports with the peer sequence number, a time counter from `tcp_cookie_time()`, and the encoded MSS index.

When a later ACK arrives, `cookie_v4_check()` first verifies that syncookies are enabled for the namespace and that the packet is an ACK without RST. If BPF cookie validation applies, it delegates to `cookie_bpf_check()`. Otherwise it calls `cookie_tcp_check()`, which rejects packets when there was no recent SYN queue overflow, validates the ACK number with `__cookie_v4_check()`, parses TCP options, adjusts timestamp echo by the secure per-flow timestamp offset, decodes timestamp-carried options with `cookie_timestamp_decode()`, and allocates a reconstructed request with `cookie_tcp_reqsk_alloc()`.

`cookie_tcp_reqsk_alloc()` allocates either an MPTCP-aware request or a normal inet request, initializes common request fields via `cookie_tcp_reqsk_init()`, then copies reconstructed MSS, timestamp, SACK, window-scale, ECN, and timestamp-offset state into the request.

After the request is reconstructed, `cookie_v4_check()` fills local/remote addresses, saves IPv4 options from the ACK, runs the security hook, synchronizes TCP-AO cookie state, looks up an output route for the response flow, recomputes the initial receive window, adjusts ECN capability against route policy, and calls `tcp_get_cookie_sock()`. `tcp_get_cookie_sock()` invokes `icsk_af_ops->syn_recv_sock()`, initializes request refcounting and RX hash state, adds the child to the accept queue if needed, and returns either the child socket, the listener socket, or `NULL` on allocation/drop failure.

## Dependencies

The file depends on TCP core state and helpers from `<net/tcp.h>`, ECN helpers from `<net/tcp_ecn.h>`, IPv4 route lookup via `<net/route.h>`, secure sequence/timestamp offset helpers from `<net/secure_seq.h>`, SipHash, and packet header accessors. It reads per-netns sysctls such as `sysctl_tcp_syncookies`, `sysctl_tcp_timestamps`, `sysctl_tcp_sack`, and `sysctl_tcp_window_scaling`.

Conditional integration exists for BPF (`CONFIG_BPF`), MPTCP (`CONFIG_MPTCP`), and SMC (`CONFIG_SMC`). Security policy enters through `security_inet_conn_request()` and flow classification before route lookup.

## Integration Points

- TCP listen path calls cookie sequence generation when deciding to send a SYN-ACK under SYN queue pressure.
- TCP input path calls `cookie_v4_check()` when an ACK might complete a cookie-backed handshake.
- TCP option parsing and timestamp generation cooperate with `cookie_init_timestamp()` and `cookie_timestamp_decode()` to preserve negotiated options without storing a request.
- IPv4 routing is used during ACK validation to recompute receive-window parameters and prepare the child socket flow.
- TCP-AO, MPTCP, BPF kfunc cookie validation, SMC disabling, RPS RX hash saving, and LSM security hooks attach specialized behavior to the rebuilt request.
- `__cookie_v4_init_sequence()` and `__cookie_v4_check()` are exported GPL symbols for other in-kernel users.

## Risks

- Cookie validation is security-sensitive: hash inputs, time-window arithmetic, ACK/SEQ off-by-one handling, and MSS index bounds must remain exact.
- Timestamp option encoding uses only low timestamp bits and must not produce an initial timestamp greater than the current TCP timestamp. Mistakes can break PAWS/timestamp behavior or option reconstruction.
- `cookie_timestamp_decode()` rejects options disabled by current sysctls. Runtime sysctl changes between SYN and ACK can intentionally invalidate a cookie ACK; changes here affect compatibility and policy enforcement.
- The reconstructed request lacks original SYN state beyond what was encoded or repeated on the ACK. Route, window, option, and security decisions are replayed and may differ from the original SYN-ACK context.
- Memory and ownership transitions in `tcp_get_cookie_sock()` are delicate: request refcounts, `reqsk_put()`, child unlock/put, accept queue insertion, and `__reqsk_free()` must stay paired.
- Optional BPF and MPTCP paths must leave skb ownership and request initialization consistent with the normal path.

## Test and Build Signals

- Build coverage should include `CONFIG_SYN_COOKIES` users with and without `CONFIG_BPF`, `CONFIG_MPTCP`, and `CONFIG_SMC`.
- Functional tests should force listen SYN queue overflow, verify that SYN cookies are sent, complete handshakes, and confirm that MSS, SACK, window scaling, timestamps, and ECN are reconstructed as expected.
- Negative tests should cover invalid cookie ACKs, expired cookies beyond `MAX_SYNCOOKIE_AGE`, disabled timestamps/SACK/window scaling after SYN-ACK, no recent overflow, failed route lookup, and security-hook rejection.
- Runtime signals include `LINUX_MIB_SYNCOOKIESRECV` and `LINUX_MIB_SYNCOOKIESFAILED`, successful child socket creation, and absence of leaked request or child socket references under stress.
