# Research: sources/linux/tools/testing/selftests/net/hwtstamp_config.c

## Purpose
Provides a small command-line utility for getting or setting hardware timestamp configuration through `SIOCGHWTSTAMP` and `SIOCSHWTSTAMP`.

## Important APIs/data structures
Important functions are `lookup_value`, `lookup_name`, `list_names`, `usage`, and `main`. Data structures include `struct ifreq`, `struct hwtstamp_config`, `tx_types`, and `rx_filters`, mapping Linux timestamp enum values to case-insensitive names.

## Control flow
`main` validates arguments, optionally parses requested TX and RX modes, opens an `AF_INET` datagram socket, fills `ifr_name` and `ifr_data`, performs the ioctl, and prints resulting flags, TX type, and RX filter.

## Dependencies
The program includes Linux UAPI headers `linux/if.h`, `linux/net_tstamp.h`, `linux/sockios.h`, socket/ioctl libc headers, and `kselftest.h` for `ARRAY_SIZE`.

## Integration points
It is a userspace helper for tests or manual validation of NIC hardware timestamp configuration. It interacts directly with network device driver ioctl handlers.

## Risks
Only known enum values are named; newer values print numerically unless arrays are updated. Interface names at or above `IFNAMSIZ` are rejected. Driver support varies and ioctl failures are reported as runtime errors.

## Test/build signals
Build success requires the kselftest headers and Linux UAPI headers. Runtime success prints `flags`, `tx_type`, and `rx_filter`; failures return 1 for socket/ioctl errors or 2 for usage errors.
