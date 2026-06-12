# Research: sources/linux/include/linux/icmp.h

## Purpose
This header provides kernel-internal ICMPv4 helpers and RFC 4884/5837 extension definitions on top of UAPI ICMP structures. It lets networking code access ICMP headers from sk_buffs, classify error types, and describe optional error extensions.

## Important APIs/Data Structures
`icmp_hdr()` returns a `struct icmphdr *` at the skb transport header. `icmp_is_err()` classifies destination unreachable, source quench, redirect, time exceeded, and parameter problem messages as ICMP errors. `ip_icmp_error_rfc4884()` extracts RFC 4884 error-extension metadata into `struct sock_ee_data_rfc4884`. The header defines extension constants such as `ICMP_EXT_ORIG_DGRAM_MIN_LEN`, `ICMP_EXT_VERSION_2`, `ICMP_EXT_OBJ_CLASS_IIO`, IIO ctype flags, `struct icmp_ext_iio_name_subobj`, and `ICMP_ERR_EXT_COUNT`.

## Control Flow
Callers normally parse an skb, use `icmp_hdr()` after transport header setup, and branch on `icmp_is_err()` for error processing. RFC 4884 extension handling is delegated to `ip_icmp_error_rfc4884()` with the original skb, transport length, and offset information.

## Dependencies
The header includes `linux/skbuff.h`, `uapi/linux/icmp.h`, and `uapi/linux/errqueue.h`. It also relies on interface-name sizing through `IFNAMSIZ` and bit helpers through the surrounding kernel include environment.

## Integration Points
The IPv4 stack, raw sockets, error queues, traceroute-style diagnostics, and sysctl-controlled ICMP extension behavior use these definitions. The UAPI include keeps wire-format ICMP type and header definitions shared with userspace.

## Risks
`icmp_hdr()` assumes the skb transport header points at a valid ICMP header; callers must validate skb length before dereferencing. ICMP error classification must stay aligned with protocol semantics because transport protocols use it to decide whether to report errors. Extension parsing must carefully honor lengths to avoid overreading malformed packets.

## Test/Build Signals
Build coverage comes from IPv4 networking configurations. Runtime signals include correct ICMP error delivery to sockets, valid RFC 4884 data in error queues, packet-fuzzing resilience, and protocol tests that verify `icmp_is_err()` decisions for each ICMP type.
