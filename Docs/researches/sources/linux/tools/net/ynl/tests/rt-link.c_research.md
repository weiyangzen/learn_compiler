# Research: sources/linux/tools/net/ynl/tests/rt-link.c

## Purpose

`rt-link.c` tests generated YNL bindings for rtnetlink link operations, including dumps, netkit creation, and extended error path reporting.

## Important APIs and Data Structures

The fixture owns an rt-link YNL socket. Helpers include `rt_link_print()`, `netkit_create()`, and `netkit_delete()`. It uses `rt_link_getlink_dump()`, `rt_link_newlink()`, `rt_link_dellink()`, generated setters for `linkinfo.kind` and netkit policy, notification dequeue APIs, and generated enum string helpers.

## Control Flow

Setup opens `ynl_rt_link_family`. `dump` dumps all links and prints core attributes. `netkit` creates a netkit link with `NETKIT_DROP`, dumps links to find it by ifindex, and deletes it. `netkit_err_msg` attempts creation with an invalid policy and asserts the extack path includes `.linkinfo.data(netkit).policy`.

## Dependencies

The file depends on libynl, `rt-link-user.h`, kselftest harness, address/interface headers, and kernel netkit support for the netkit-specific tests.

## Integration Points

The Makefile builds it as a generated test program. Other tests, such as `netdev.c`, reuse rt-link generated APIs for device creation.

## Risks

Netkit may not be available in all kernels. The extack string assertion is intentionally specific and can fail on wording/path changes. Notification echo is used to recover ifindex after creation.

## Test and Build Signals

Signals include non-empty link dump, successful netkit create/delete, finding the new ifindex in dumps, and expected failure plus extack text for invalid policy.
