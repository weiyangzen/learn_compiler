# Research: sources/linux/net/core/secure_seq.c

## Purpose

`secure_seq.c` generates per-flow secure TCP initial sequence numbers, timestamp offsets, and ephemeral-port hash values for IPv4 and IPv6. It uses a lazily initialized random SipHash key and folds address, port, and time-seed inputs into stable but secret-dependent values.

## Important APIs and Data Structures

- `net_secret` is a `siphash_aligned_key_t` shared by the enabled INET/IPv6 helpers.
- `net_secret_init()` initializes `net_secret` once with `net_get_random_once()`.
- `seq_scale()` adds a real-time clock component to TCP sequence hashes, approximating a bounded-resolution TCP sequence clock.
- IPv6 exports are `secure_tcpv6_seq_and_ts_off()` and `secure_ipv6_port_ephemeral()`.
- IPv4 exports are `secure_tcp_seq_and_ts_off()` and `secure_ipv4_port_ephemeral()`.
- `union tcp_seq_and_ts_off` carries the 64-bit hash as split TCP sequence and timestamp-offset fields.

## Control Flow

For TCP sequence generation, the caller supplies source/destination addresses and ports plus the network namespace. The helper initializes the shared secret if needed, hashes the flow tuple with SipHash, clears the timestamp offset when `net->ipv4.sysctl_tcp_timestamps` is not exactly enabled, then scales the sequence field with `seq_scale()`.

For ephemeral port hashing, the helper hashes source address, destination address, destination port, and a time seed derived from `jiffies / EPHEMERAL_PORT_SHUFFLE_PERIOD`. IPv4 uses `siphash_4u32()` while IPv6 builds an aligned compound structure and hashes through the destination-port field.

## Dependencies

The file depends on random initialization, SipHash, jiffies, high-resolution real time, TCP sequence/timestamp structures, network namespace IPv4 sysctls, IPv4 and IPv6 address types, and Kconfig gates for `CONFIG_INET` and `CONFIG_IPV6`.

## Integration Points

TCP and transport code call these helpers when choosing initial sequence numbers, timestamp offsets, and ephemeral port offsets. The functions are exported for in-kernel users, with IPv4 TCP sequence and ephemeral helpers exported GPL-only. The namespace timestamp sysctl influences whether timestamp offsets are returned.

## Risks

The security of all generated values depends on preserving one-time random secret initialization and avoiding predictable replacement of SipHash inputs. The comment notes that IPv4 TCP sequence and IPv4 ephemeral port hashing overlap if the source port were zero, relying on TCP source ports never being zero. Timestamp offset clearing must track the namespace sysctl correctly to avoid exposing nonzero offsets when timestamps are disabled. Time-seed period changes affect port randomization stability and churn.

## Test and Build Signals

Build signals include `CONFIG_INET`-only, `CONFIG_IPV6`-only, both-enabled, and neither-enabled combinations. Runtime signals include nonconstant sequence values for repeated calls over time, stable hash dependence on flow tuple within the same secret and time bucket, timestamp offsets zeroed when TCP timestamps are disabled, and ephemeral port hash changes across shuffle periods.
