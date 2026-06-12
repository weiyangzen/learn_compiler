# Research: sources/linux/tools/net/ynl/tests/rt-addr.c

## Purpose

`rt-addr.c` validates route-address YNL bindings by dumping addresses and checking for IPv4 and IPv6 addresses configured by the wrapper.

## Important APIs and Data Structures

The fixture stores an rt-addr YNL socket. The test uses `rt_addr_getaddr_req_alloc()`, `rt_addr_getaddr_dump()`, generated free helpers, `struct rt_addr_getaddr_rsp`, `_hdr.ifa_index`, `_len.address`, `inet_pton()`, `inet_ntop()`, and `if_indextoname()`.

## Control Flow

Setup opens `ynl_rt_addr_family`. The `dump` test prepares expected `192.168.1.1` and `2001:db8::1`, allocates a dump request, runs `getaddr` dump, asserts the dump is non-empty, prints addresses, and marks whether the expected v4 and v6 addresses were seen.

## Dependencies

The file depends on libynl, `rt-addr-user.h`, kselftest harness, address conversion APIs, and network interface APIs.

## Integration Points

`rt-addr.sh` calls `ynl_nsim_lib.sh`, which assigns the expected addresses to `nsim0` before this binary runs.

## Risks

The assertions rely on wrapper-configured addresses and privileged network setup. Address length handling is explicit for 4 and 16 bytes; other lengths are printed but fail the expectation.

## Test and Build Signals

Good signals are socket creation, non-null and non-empty dump, successful name/address formatting, and both expected addresses found.
