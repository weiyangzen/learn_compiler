# Research: sources/linux/drivers/w1/w1_netlink.c

## Purpose
This file implements the 1-Wire connector/netlink transport when `CONFIG_W1_CON` and connector support are available. It receives user requests for master, slave, and bus-list operations; schedules bus work on the owning 1-Wire master thread; and sends notifications or replies back through connector netlink. When the feature is not configured, it provides inert stubs for the exported netlink entry points.

## Important APIs/Data Structures
The exported APIs are `w1_netlink_send()`, `w1_init_netlink()`, and `w1_fini_netlink()`. Internal request state is bundled in `struct w1_cb_block`, which owns the copied request, reply buffer pointers, connector port id, maximum reply length, and reference count. `struct w1_cb_node` embeds `struct w1_async_cmd` and ties one parsed `struct w1_netlink_msg` to a master or slave. The file operates on `struct cn_msg`, `struct w1_netlink_msg`, and `struct w1_netlink_cmd`.

## Control Flow
`w1_init_netlink()` registers `w1_cn_callback()` under the W1 connector id. The callback validates connector flags and message lengths, handles `W1_LIST_MASTERS` immediately, allocates a `w1_cb_block` for async master/slave operations, resolves the target master or slave, then queues `w1_cb_node` entries on the master's async list and wakes the master thread. `w1_process_cb()` runs under the master bus mutex, optionally selects a slave, iterates commands, executes read/write/touch/reset/search/add/remove/list operations, queues command replies and status messages, drops references, and frees/sends the block when the reference count reaches zero.

## Dependencies
The implementation depends on connector netlink (`cn_add_callback()`, `cn_netlink_send()` and `cn_netlink_send_mult()`), socket buffer netlink metadata, slab allocation, and the 1-Wire internals declared through `w1_internal.h`. It calls master/slave helpers such as `w1_search_master_id()`, `w1_search_slave()`, `w1_reset_bus()`, `w1_reset_select_slave()`, `w1_read_block()`, `w1_write_block()`, `w1_touch_block()`, `w1_search_process_cb()`, and slave attach/detach helpers.

## Integration Points
The file is the userspace control bridge for the W1 subsystem and the kernel notification bridge for add/remove events. Masters integrate by maintaining async command lists and exposing the thread that consumes `struct w1_async_cmd`. Userspace integrates through connector messages using the ABI structures in `w1_netlink.h`, including optional `W1_CN_BUNDLE` reply bundling.

## Risks
The parser is length-driven over flexible arrays, so incorrect `len` handling would create out-of-bounds reads or malformed replies; the code defends with `-E2BIG` and `-EPROTO` checks. Reply bundling shares a mutable `w1_cb_block` across async callbacks, so reference counting and early direct error sends are critical. Searches estimate slave-list reply space and may split replies. Some errors are deliberately converted after direct reporting, such as allowing requests for nonexistent devices.

## Test/Build Signals
Build coverage requires `CONFIG_W1_CON` plus connector support, or the stub branch should compile cleanly without it. Runtime signals include successful connector callback registration, `W1_LIST_MASTERS` returning master ids, master/slave command replies carrying status messages, search/list replies split without truncation, unknown connector flags returning `-EINVAL`, and module/subsystem teardown removing the callback with `w1_fini_netlink()`.
