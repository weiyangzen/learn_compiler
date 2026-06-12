# Research: sources/linux/tools/testing/selftests/net/af_unix/diag_uid.c

## Purpose
This kselftest verifies that AF_UNIX socket diagnostics can report the owning UID through `UNIX_DIAG_UID`, both in the original user namespace and after `CLONE_NEWUSER`.

## Important APIs/Data Structures
The fixture stores a netlink socket, an AF_UNIX socket, its inode, and its `SO_COOKIE`. Variants toggle `unshare` and `udiag_show`. The test uses `NETLINK_SOCK_DIAG`, `SOCK_DIAG_BY_FAMILY`, `struct unix_diag_req`, `struct rtattr`, and the `UNIX_DIAG_UID` attribute.

## Control Flow
Setup optionally unshares a user namespace, opens diagnostic and UNIX sockets, obtains the socket inode with `fstat`, and reads the cookie via `getsockopt(SO_COOKIE)`. The test sends a targeted diagnostic request for that inode/cookie, receives one response, renders the returned attributes, and asserts that the UID equals `getuid()`.

## Dependencies
Runtime depends on AF_UNIX socket diagnostic support, user namespace support for the second variant, and kernel headers defining UNIX diagnostic UAPI.

## Integration Points
It integrates with the AF_UNIX Makefile and kselftest harness. It talks directly to the kernel socket diagnostic netlink interface rather than using higher-level tools.

## Risks
The response parser expects one relevant attribute and does not deeply walk multiple attributes. User namespace creation can be disabled by system policy, causing setup failure rather than a soft skip.

## Test/Build Signals
Success means `sendmsg` returns positive bytes and the response contains `SOCK_DIAG_BY_FAMILY` with `UNIX_DIAG_UID == getuid()`. Failures indicate missing diag support, namespace restrictions, bad cookie/inode matching, or changed attribute layout.
