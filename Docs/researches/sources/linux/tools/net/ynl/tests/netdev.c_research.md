# Research: sources/linux/tools/net/ynl/tests/netdev.c

## Purpose

`netdev.c` tests generated YNL bindings for the netdev family, including device dumps, direct get requests, and multicast notification handling.

## Important APIs and Data Structures

The fixture has netdev and rt-link YNL sockets. Helpers include `netdev_print_device()`, `veth_create()`, and `veth_delete()`. The test uses `netdev_dev_get_dump()`, `netdev_dev_get()`, `ynl_subscribe()`, `ynl_ntf_check()`, `ynl_ntf_dequeue()`, generated string converters, and rt-link new/delete helpers.

## Control Flow

Setup opens the netdev socket. `dump` prints all devices. `get` chooses the first dumped ifindex and requests it directly. `ntf_check` subscribes to the `mgmt` multicast group, opens an rt-link socket, creates a veth with echo notifications, checks/dequeues netdev notifications, drains extras, deletes the veth, and asserts at least one notification arrived.

## Dependencies

The file depends on libynl, `netdev-user.h`, `rt-link-user.h`, kselftest harness, and interface-name APIs.

## Integration Points

It is built by the tests Makefile as `TEST_GEN_PROGS`. It cross-validates netdev notifications using rt-link operations generated from another family.

## Risks

Notification timing and device creation require privileges and kernel support. The print helper assumes feature fields are meaningful when present. Teardown destroys `ys_link` only if it was opened.

## Test and Build Signals

Good signals are successful dumps/gets, valid ifindex-to-name mapping, printed XDP/XSK features, successful multicast subscription, veth create/delete, and observed notification.
