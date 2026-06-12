# Research: sources/linux/tools/testing/selftests/net/icmp_rfc4884.c

## Purpose
This kselftest validates Linux error-queue reporting for RFC 4884 ICMP extension metadata. It injects crafted ICMPv4 and ICMPv6 port-unreachable packets, with and without extension objects, and checks that `sock_extended_err.ee_rfc4884` reports the expected extension offset and invalid-extension flag.

## Important APIs and Data Structures
`struct sockaddr_inet` wraps IPv4 and IPv6 socket addresses with a length. `struct ip_case_info` captures per-family socket levels, receive-error options, raw protocol, packet builder, and minimum original-datagram payload. Helpers build original UDP datagrams, ICMP error packets, RFC 4884 extension headers, and Internet checksums. The test uses `IP_RECVERR`, `IP_RECVERR_RFC4884`, `IPV6_RECVERR`, `IPV6_RECVERR_RFC4884`, `MSG_ERRQUEUE`, and `SO_EE_RFC4884_FLAG_INVALID`.

## Control Flow
The fixture unshares a network namespace and brings loopback up. Each fixture variant describes IPv4 or IPv6, extension presence, payload length, bad checksum, and malformed object length. The test opens a UDP datagram socket, enables error queue options, binds it to loopback, opens a raw ICMP socket, builds the selected ICMP error packet, sends it to loopback, polls for `POLLERR`, reads `recvmsg(..., MSG_ERRQUEUE)`, and validates RFC 4884 fields in the control message.

## Dependencies
It depends on raw sockets, `CLONE_NEWNET`, loopback configuration via `ioctl(SIOCSIFFLAGS)`, Linux ICMP and error-queue UAPI headers, and `kselftest_harness.h`.

## Integration Points
The source is a standalone selftest binary driven by the kselftest harness. It exercises kernel ICMP input, UDP socket error demultiplexing, and extended error queue export for both `SOL_IP` and `SOL_IPV6`.

## Risks
Raw socket creation and namespace setup require sufficient privileges. The crafted checksum logic intentionally omits IPv6 pseudo-header checksum behavior, so this test is tied to the kernel path being exercised by raw local delivery. Malformed variants must continue matching kernel RFC 4884 validation rules.

## Test/Build Signals
Build success requires the selftest harness and Linux headers exposing RFC 4884 error fields. Runtime pass is each fixture variant completing without assertion failure; failures identify socket setup, packet send, missing error queue notification, wrong offset, or wrong invalid flag.
