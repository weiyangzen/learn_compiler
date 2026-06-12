# Research: sources/linux/net/unix/sysctl_net_unix.c

## Purpose
This file registers the per-network-namespace AF_UNIX sysctl table. It currently exposes `net.unix.max_dgram_qlen`, which controls the default maximum receive backlog for Unix datagram sockets.

## Important APIs/data structures
- `unix_table[]` contains one `ctl_table` entry named `max_dgram_qlen` with mode `0644` and `proc_dointvec` handler.
- `unix_sysctl_register()` installs the table under `net/unix` for a namespace.
- `unix_sysctl_unregister()` removes the namespace table and frees per-net copies.

## Control flow
- For `init_net`, registration reuses the static `unix_table` whose data points at `init_net.unx.sysctl_max_dgram_qlen`.
- For non-init namespaces, registration duplicates the table with `kmemdup()` and rewrites the data pointer to that namespace's `net->unx.sysctl_max_dgram_qlen`.
- On unregister, it obtains the table from `net->unx.ctl->ctl_table_arg`, unregisters it, and frees the duplicated table for non-init namespaces.

## Dependencies
- Depends on `CONFIG_SYSCTL`, sysctl registration APIs, net namespace storage, and AF_UNIX declarations in `af_unix.h`.
- `unix_net_init()` in `af_unix.c` initializes `net->unx.sysctl_max_dgram_qlen` before calling registration.

## Integration points
- `unix_create1()` reads `net->unx.sysctl_max_dgram_qlen` to initialize `sk->sk_max_ack_backlog` for new AF_UNIX sockets.
- Users can tune the value through `/proc/sys/net/unix/max_dgram_qlen` when sysctl/procfs support is present.

## Risks
- The static table's `.data` points to `init_net`; non-init namespaces must use duplicated tables or writes would affect the wrong namespace.
- Registration failure must free only duplicated tables; freeing the static table would corrupt init namespace state.
- Callers assume `net->unx.ctl` is valid on unregister, so namespace init must unwind carefully if registration fails.

## Test/build signals
- Build with `CONFIG_SYSCTL=y` and with it disabled to validate header stubs.
- Net namespace tests should confirm each namespace has an independent `max_dgram_qlen` value.
- Datagram socket tests should verify newly created sockets pick up the tuned backlog value.
