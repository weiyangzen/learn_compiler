# Research: sources/linux/fs/proc/proc_net.c

## Purpose
Implements network-namespace-aware proc entry helpers and the `/proc/<pid>/net` directory bridge.

## Important APIs/data structures
Exported creation helpers include `proc_create_net_data()`, `proc_create_net_data_write()`, `proc_create_net_single()`, and `proc_create_net_single_write()`. `proc_net_seq_ops` and `proc_net_single_ops` open seq/single files with an associated `struct net`. `proc_net_inode_operations` and `proc_net_operations` implement task-relative `/proc/<pid>/net`.

## Control flow
Net proc file open grabs the namespace from the parent proc entry, stores it in seq private state, and releases it on close. Creation helpers allocate a proc entry, force lookup revalidation, attach seq or single callbacks, and register it. Per-network-namespace init creates an anchor `net` proc directory and a `stat` subdirectory; `/proc/net` is a symlink to `self/net`.

## Dependencies
Depends on network namespaces, procfs generic registration, seq_file, BPF iterator net private state, namespace proxy access, user namespace uid/gid mapping, and pernet operations.

## Integration points
Network subsystems use the exported helpers to create namespace-specific proc files. PID proc directories delegate `net` lookups and readdir to the current target task's net namespace.

## Risks
Namespace lifetime handling is critical; missing `get_net()`/`put_net()` or tracker use can race netns teardown. `/proc/<pid>/net` dentries must be revalidated because `setns(CLONE_NEWNET)` changes the visible entries. The anchor PDE is manually allocated and never normally instantiated as an inode.

## Test/build signals
Build requires `CONFIG_NET` for real initialization. Runtime signals include `/proc/net -> self/net`, per-netns file visibility after `setns`, correct uid/gid ownership from net user namespace, and no stale entries after network namespace exit.
