# Research: sources/linux/tools/testing/selftests/net/rtnetlink.py

## Purpose

`rtnetlink.py` is a small Python kselftest for rtnetlink multicast address dumping. It verifies that at least one interface, normally loopback, reports the IPv4 all-hosts multicast address.

## Important APIs/Data Structures

- `IPV4_ALL_HOSTS_MULTICAST` is the packed multicast address `224.0.0.1`.
- `dump_mcaddr_check(rtnl)` calls `rtnl.getmulticast({"ifa-family": socket.AF_INET}, dump=True)`.
- The result list is filtered for entries whose `multicast` field matches the constant.
- `RtnlAddrFamily`, `ksft_run`, `ksft_ge`, and `ksft_exit` come from `lib.py`.

## Control Flow

`main()` constructs `RtnlAddrFamily`, runs `dump_mcaddr_check` through the kselftest Python runner, and exits through `ksft_exit()`. The check dumps IPv4 multicast addresses and asserts the match count is at least one.

## Dependencies

It depends on the local Python kselftest rtnetlink library, Python 3, rtnetlink multicast address dump support, and an interface with IPv4 all-hosts multicast membership.

## Integration Points

The test integrates Python kselftest helpers with the rtnetlink address-family API. It validates the kernel netlink response shape through the parsed `multicast` field.

## Risks

If loopback or IPv4 multicast setup is disabled, the assertion may fail. The test is intentionally narrow and does not validate every multicast dump field.

## Test/Build Signals

Passing `ksft_ge` means at least one all-hosts multicast entry was found. Failures report `No interface found with the IPv4 all-hosts multicast address` through the Python kselftest framework.
