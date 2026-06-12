# Research: sources/linux/tools/testing/selftests/net/nettest.c

## Purpose
`nettest.c` is a general-purpose networking selftest helper for exercising socket bind, connect, send/receive, namespace, device binding, multicast, TCP MD5, XFRM, freebind, DS field, and expected-address/device validation behavior.

## Important APIs/Data Structures
`struct sock_args` centralizes local/remote addresses, expected addresses, socket type/protocol/family, device names, namespace names, TCP MD5 settings, multicast group, XFRM use, and behavior flags. Major helpers include `switch_ns()`, `tcp_md5sig()`, `resolve_devices()`, `convert_addr()`, `show_sockstat()`, `send_msg*()`, `socket_read*()`, `msg_loop()`, `msock_init()`, `lsock_init()`, `do_server()`, `connectsock()`, `do_client()`, and IPC helpers for combined client/server mode.

## Control Flow
`main()` parses many short and long options, validates combinations, resolves default protocols, and chooses one of three modes: combined forked client/server (`-B`), server (`-s`), or client. Server mode optionally switches namespace, creates a listening or datagram/multicast socket, configures socket options, signals readiness over IPC, accepts or receives traffic, and echoes data unless interactive. Client mode optionally switches namespace, creates and configures a socket, connects when needed, sends data, and validates local/remote addresses and device indices.

## Dependencies
Build dependencies are libc, Linux networking UAPI headers, TCP/UDP/IP/XFRM headers, and getopt support. Runtime depends on requested features: namespaces require root and `/run/netns`, TCP MD5 needs kernel support, multicast needs appropriate routing/device options, XFRM needs policy support, and device binding needs interface lookup through ioctl.

## Integration Points
Many shell selftests can use this binary as a flexible endpoint rather than maintaining custom clients. Its command-line contract is the main integration surface, especially `-N`/`-O` for namespaces, `-d`/`-I` for devices, `-0`..`-3` for expected results, and `-B` for self-contained client/server runs.

## Risks
The broad option surface means invalid combinations are easy; the program catches many but not all semantic conflicts. Nonblocking connect and select timeouts can be timing-sensitive. Namespace and device lookups require privileges and current iproute2-created namespace paths.

## Test/Build Signals
Success is exit status `0` after the chosen socket exchange or bind-only check. It logs timestamped client/server messages unless `-q` is set; errors include syscall context and return nonzero.
