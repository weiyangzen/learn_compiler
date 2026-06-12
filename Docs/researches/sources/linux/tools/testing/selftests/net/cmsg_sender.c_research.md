# Research: sources/linux/tools/testing/selftests/net/cmsg_sender.c

## Purpose
`cmsg_sender.c` is a configurable packet sender used by multiple network selftests to exercise socket options and ancillary control messages. It can send UDP, ICMP, or raw packets over IPv4 or IPv6 while setting mark, priority, TXTIME, timestamping, TOS/TCLASS, TTL/HOPLIMIT, dont-fragment, and IPv6 extension-header controls.

## Important APIs and Data Structures
`struct options` captures command-line state for socket family/type/protocol, send size/count, `MSG_MORE`, setsockopt values, cmsg values, TXTIME, and timestamping. `struct option_cmsg_u32` models enabled 32-bit cmsg options. Key helpers are `cs_parse_args()`, `memrnd()`, `ca_write_cmsg_u32()`, `cs_write_cmsg()`, `cs_read_cmsg()`, and `ca_set_sockopts()`.

The program uses `sendmsg()` with `struct msghdr`, `struct cmsghdr`, `CMSG_SPACE`, and `CMSG_DATA`. It reads timestamp reports from `MSG_ERRQUEUE` using `struct scm_timestamping` and `struct sock_extended_err`.

## Control Flow
`main()` parses options, allocates a random payload, resolves the destination, creates the socket, initializes protocol-specific payload headers, applies requested setsockopts, records realtime and monotonic clocks, prepares the message and cmsg buffer, sends `num_pkt` messages, optionally flushes `MSG_MORE` with a zero-length write, and optionally polls the error queue for transmit timestamps.

## Dependencies
The file depends on Linux socket UAPI headers for error queue, timestamping, ICMP/ICMPv6, UDP, and TXTIME definitions. It includes `kselftest.h` for helpers such as `ARRAY_SIZE`.

## Integration Points
Shell tests such as `cmsg_ip.sh`, `cmsg_so_mark.sh`, `cmsg_so_priority.sh`, and `cmsg_time.sh` use this binary as the packet generator and treat its exit codes and timestamp output as assertions.

## Risks
Argument parsing uses `atoi()` and does little range validation. The raw-socket path writes a UDP header into the buffer and mutates `sin6_port`, which is specialized for the tests. Timestamp output parsing is textual and tied to `cs_read_cmsg()` formatting. Some options require capabilities, qdisc setup, or kernel feature support.

## Test and Build Signals
Build success requires the Linux headers that define the socket options used here. Runtime success returns `0`; documented nonzero return codes distinguish send failures, cmsg write/read failures, socket setup failures, and timestamp/error-queue failures.
