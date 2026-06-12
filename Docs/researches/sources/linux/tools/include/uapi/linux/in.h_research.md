# Research: sources/linux/tools/include/uapi/linux/in.h

## Purpose

`in.h` defines Linux IPv4 socket UAPI constants and structures: IP protocol numbers, socket options, multicast request payloads, packet-info structures, `sockaddr_in`, and legacy classful address macros.

## Important APIs and Data Structures

Important structures include `in_addr`, `ip_mreq`, `ip_mreqn`, `ip_mreq_source`, `ip_msfilter`, `group_req`, `group_source_req`, `group_filter`, `in_pktinfo`, and `sockaddr_in`. Constants include `IPPROTO_*`, `IP_*` socket options, path MTU discovery modes, multicast filter modes, `IP_MSFILTER_SIZE()`, `GROUP_FILTER_SIZE()`, `IN_CLASS*`, and `INADDR_*`.

## Control Flow

Applications use these definitions with socket creation, `setsockopt`, `getsockopt`, bind/connect/send APIs, and multicast membership operations. Conditional `__UAPI_DEF_*` guards let libc decide which duplicate definitions Linux should expose.

## Dependencies

The file includes `<linux/types.h>`, `<linux/stddef.h>`, `<linux/libc-compat.h>`, `<linux/socket.h>`, and `<asm/byteorder.h>`.

## Integration Points

It integrates Linux kernel headers with libc networking headers and IPv4 socket APIs, including multicast source filtering and packet metadata delivery.

## Risks

Conditional definition macros affect whether types are visible, so standalone tools and libc builds can see different surfaces. Flexible multicast filters require correct buffer sizing. Some classful macros are legacy and should not be used as modern subnet logic.

## Test and Build Signals

Signals include libc compatibility builds, IPv4 socket option round trips, multicast join/source-filter tests, packet-info receive tests, and compile checks for guarded structure definitions.
