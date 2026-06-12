# Research: sources/linux/tools/testing/selftests/net/tcp_fastopen_backup_key.c

## Purpose
This C selftest stresses TCP Fast Open key rotation across many `SO_REUSEPORT` listeners. It verifies that adding a backup key and then promoting it to primary does not create windows where client cookies are rejected.

## Important APIs/Data Structures
- `TCP_FASTOPEN_KEY` is defined locally when headers do not provide it.
- `N_LISTEN` creates ten listening sockets on the same port.
- `get_keys()` and `set_keys()` read/write keys through either `TCP_FASTOPEN_KEY` sockopt or `/proc/sys/net/ipv4/tcp_fastopen_key`.
- `build_rcv_fd()` creates listener sockets, enables `SO_REUSEPORT` and `TCP_FASTOPEN`, and seeds per-socket keys.
- `connect_and_send()` sends one byte with `MSG_FASTOPEN`.
- `rotate_key()` performs the two-phase backup-key install and primary/backup swap.
- `run_one_test()` drives 10000 fast-open connections through epoll while rotating keys periodically.

## Control Flow
`main()` parses `-4`, `-6`, `-s`, and `-r`, opens the proc key file, seeds randomness, and runs the IPv4 or IPv6 case. Each run builds all listeners, registers them in epoll, repeatedly sends a one-byte fast-open request, optionally rotates one listener key every 50 loops, accepts whichever listener fires, reads the byte, closes the accepted and sender sockets, and finally closes all listeners.

## Dependencies
The test depends on TCP Fast Open, `MSG_FASTOPEN`, `TCP_FASTOPEN`, `TCP_FASTOPEN_KEY`, epoll, loopback IPv4/IPv6, `SO_REUSEPORT`, and access to `/proc/sys/net/ipv4/tcp_fastopen_key` even when per-socket sockopts are used. It uses `kselftest.h` for `ARRAY_SIZE`.

## Integration Points
The companion shell wrapper runs this binary inside a dedicated net namespace, enables `net.ipv4.tcp_fastopen=3`, flushes TCP metrics, and checks `TcpExtTCPFastOpenPassiveFail`. The C file provides the actual load and key rotation behavior; the shell script supplies the namespace and counter validation.

## Risks
The test uses random keys and high loop count, so failures may be intermittent if the kernel mishandles rotation windows. When using procfs keys, writes affect namespace-global TFO state. The test exits with `error(1, ...)` on most failures rather than producing granular kselftest subresults.

## Test/Build Signals
Compilation requires TCP and epoll headers. Runtime success prints `PASS` to stderr and exits zero. The stronger pass signal comes from the wrapper confirming `TcpExtTCPFastOpenPassiveFail` remains zero after all combinations.
