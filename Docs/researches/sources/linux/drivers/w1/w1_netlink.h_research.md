# Research: sources/linux/drivers/w1/w1_netlink.h

## Purpose
This header defines the 1-Wire connector/netlink ABI used by kernel and userspace to exchange W1 bus notifications and commands. It also declares the kernel-side netlink initialization, teardown, and notification functions.

## Important APIs/Data Structures
`enum w1_cn_msg_flags` currently defines `W1_CN_BUNDLE` for packed replies. `enum w1_netlink_message_types` identifies slave add/remove notifications, master add/remove notifications, master command messages, slave command messages, and master-list requests. `struct w1_netlink_msg` carries message type, status, payload length, a master or slave id union, and flexible payload data. `enum w1_commands` defines read, write, search, alarm search, touch, reset, slave add/remove, and slave list commands. `struct w1_netlink_cmd` carries an individual command id, reserved byte, payload length, and flexible command data.

## Control Flow
This header has no executable control flow. It establishes the wire layout consumed by `w1_netlink.c`: connector packets contain `struct cn_msg`, followed by one or more `struct w1_netlink_msg`, each optionally containing one or more `struct w1_netlink_cmd`.

## Dependencies
It depends on fixed-width ABI types from `<asm/types.h>`, connector definitions from `<linux/connector.h>`, and W1 internal master/slave type visibility through `w1_internal.h` for the kernel function prototypes.

## Integration Points
Kernel users call `w1_netlink_send()` for W1 notifications and call `w1_init_netlink()`/`w1_fini_netlink()` during subsystem setup and teardown. Userspace tools must match the structure packing and length fields in this header to issue commands and parse status or data replies.

## Risks
This is an ABI header, so field order, widths, enum values, and flexible-array framing are compatibility-sensitive. The `status` field stores negated errno values in an unsigned byte, limiting how errors are represented. Any command extension must preserve existing enum meanings and length-driven parsing.

## Test/Build Signals
Build signals are clean inclusion from both W1 kernel code and any UAPI-style users. Runtime validation comes indirectly from `w1_netlink.c`: command packets using these layouts should parse, unknown message types should be rejected, and bundled replies should remain decodable as repeated `cn_msg`/`w1_netlink_msg`/`w1_netlink_cmd` records.
