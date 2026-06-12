# Research: sources/linux/include/uapi/linux/errqueue.h

## Purpose
This header defines structures and constants for Linux socket error queue ancillary data, including extended errors, zero-copy notifications, transmit-time errors, and timestamping control messages.

## Important APIs/data structures
`struct sock_extended_err` carries an errno, origin, type, code, padding, info, and either generic `ee_data` or RFC 4884 extension metadata. `struct sock_ee_data_rfc4884` describes extension length and flags. `SO_EE_ORIGIN_*` constants classify local, ICMP, ICMPv6, TX status, zero-copy, TXTIME, and timestamping origins. `SO_EE_OFFENDER()` points to the offender sockaddr following an error record.

`struct scm_timestamping` and `struct scm_timestamping64` provide three timestamp slots for socket timestamping. The timestamping enum describes send, scheduler, ACK, and completion timestamps.

## Control flow
Applications enable socket options that place records on the error queue, then call `recvmsg()` with `MSG_ERRQUEUE`. Control messages contain `sock_extended_err`, optional offender address, and optional timestamping data. Callers interpret origin, code, info, and timestamps according to the socket feature that generated the queue entry.

## Dependencies
The header includes `linux/types.h` and `linux/time_types.h`. In kernel builds, `scm_timestamping` uses `__kernel_old_timespec`; in userspace it uses `struct timespec`, while `scm_timestamping64` always uses `__kernel_timespec`.

## Integration points
It integrates with IPv4/IPv6 ICMP errors, socket timestamping, transmit scheduling, zero-copy send completion, and networking diagnostics. It is consumed through ancillary data APIs rather than direct ioctl calls.

## Risks
Timestamp structure layout differs between legacy and 64-bit timestamping paths, so y2038-safe code should prefer the 64-bit form where applicable. Offender address access assumes the sockaddr immediately follows the extended error, so recvmsg buffer sizing and alignment matter. Origins can share numeric code values with different meanings.

## Test/build signals
Build tests should cover userspace and kernel conditional layouts. Runtime tests can trigger local errors, ICMP errors, zero-copy completions, and timestamping events, then validate origin, code, offender address, and timestamp slot interpretation.
