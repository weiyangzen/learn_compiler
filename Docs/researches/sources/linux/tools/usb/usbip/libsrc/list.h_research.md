# Research: sources/linux/tools/usb/usbip/libsrc/list.h

## Purpose

`list.h` provides a small user-space copy of the Linux kernel doubly linked list primitives used by usbip.

## Important APIs/Data Structures

`struct list_head`, `LIST_HEAD_INIT`, `LIST_HEAD`, `INIT_LIST_HEAD()`, `list_add()`, `list_del()`, `list_entry()`, `list_for_each()`, `list_for_each_safe()`, and `container_of()` are the primary APIs.

## Control Flow

Callers initialize a sentinel head, embed `struct list_head` in container objects, add nodes after the head, iterate through next pointers, and delete nodes by relinking neighbors and poisoning the removed node.

## Dependencies

It is standalone C but relies on GNU `typeof` in `container_of()` and defines its own `offsetof` macro.

## Integration Points

The usbip host driver code uses it to maintain exported-device lists in `struct usbip_host_driver`.

## Risks

There is no list-empty helper or runtime validation. Deleted entries are poisoned and must not be reused without reinitialization. GNU C extensions are required.

## Test/Build Signals

Build signals come from usbip library consumers compiling and iterating exported-device lists correctly.
