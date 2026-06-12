# Research: sources/linux/net/xdp/xsk_diag.c

## Purpose

`xsk_diag.c` implements SOCK_DIAG monitoring for AF_XDP sockets, allowing tools to dump socket identity, ring configuration, UMEM state, memory info, and statistics.

## Important APIs/Data Structures

- `xsk_diag_handler` registers the AF_XDP diagnostic family handler.
- `xsk_diag_fill()` emits one netlink diagnostic record.
- `xsk_diag_put_info()`, `xsk_diag_put_rings_cfg()`, `xsk_diag_put_umem()`, and `xsk_diag_put_stats()` add optional attributes.
- `xsk_diag_dump()` iterates the per-net PF_XDP socket list.

## Control Flow

The handler accepts only dump requests. Netlink dump iteration locks `net->xdp.lock`, walks sockets from the saved position, and calls `xsk_diag_fill()`. Fill creates a `SOCK_DIAG_BY_FAMILY` message, saves socket cookie and inode, locks the XDP socket, skips unbound sockets, conditionally appends requested attributes, and cancels the message if it runs out of space.

## Dependencies

The file depends on `NETLINK_SOCK_DIAG`, AF_XDP socket lists initialized by `xsk.c`, XDP diagnostic UAPI structures, netlink attributes, socket memory-info helpers, and ring stat helpers from `xsk_queue.h`.

## Integration Points

It is enabled by `CONFIG_XDP_SOCKETS_DIAG` and registers independently as a module or built-in object. User tools such as `ss` can request PF_XDP diagnostics through the generic sock_diag netlink interface.

## Risks

Diagnostic dumps must avoid racing socket unbind/release, so they hold `net->xdp.lock` and each socket mutex while reading state. Unbound sockets are omitted. Large requested attribute sets can hit message-size limits and force dump retry behavior.

## Test/Build Signals

Build depends on diagnostic config. Runtime tests include netlink dump rejection without `NLM_F_DUMP`, successful dumps of bound sockets, requested `XDP_SHOW_*` attribute combinations, stats matching getsockopt counters, and module unload unregistering the handler.
