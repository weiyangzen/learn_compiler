# Research: sources/linux/tools/testing/selftests/net/so_rcv_listener.c

## Purpose
`so_rcv_listener.c` is a UDP receiver helper that verifies received control messages for packet mark or priority. It is designed to test `SO_RCVMARK` and `SO_RCVPRIORITY` delivery to listeners.

## Important APIs and Data Structures
`struct options opt` stores the expected value, the send-side option name (`SO_MARK` or `SO_PRIORITY`), the receive option name (`SO_RCVMARK` or `SO_RCVPRIORITY`), and destination host/service. The receive path uses `recvmsg`, a control buffer sized with `CMSG_SPACE(sizeof(__u32))`, and scans `cmsghdr` entries.

## Control Flow
The program parses `-M val` or `-P val` plus host and port. It infers IPv4 versus IPv6 from the host string, creates a UDP socket, enables the selected receive option, binds to the requested address and port, receives one datagram with ancillary data, scans for a `SOL_SOCKET` cmsg of the expected send-side type, and compares the received value to `opt.val`.

## Dependencies
It depends on UDP sockets, `SO_RCVMARK` or `SO_RCVPRIORITY` support, `SO_MARK`/`SO_PRIORITY` cmsg delivery, IPv4/IPv6 address parsing, and an external sender that transmits a datagram with the corresponding metadata.

## Integration Points
The file is a listener-side companion for shell or C tests that configure send-side mark/priority and then send to this process. It returns negative errno-style values to help wrappers distinguish failure modes.

## Risks
The option parser allows only one of `-M` or `-P`; specifying neither leaves option names zero and leads to invalid socket behavior. It blocks in `recvmsg` until a sender arrives. IPv6 detection by presence of `:` is simple but sufficient for numeric test addresses.

## Test/Build Signals
On success it prints `Received value: <n>` and exits `0`. Failures print perror output or explicit mismatch/no-cmsg messages and return a negative errno-derived value.
