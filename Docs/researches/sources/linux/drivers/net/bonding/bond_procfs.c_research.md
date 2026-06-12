# Research: sources/linux/drivers/net/bonding/bond_procfs.c

## Purpose
This file implements the legacy read-only `/proc/net/bonding/<bond>` status interface. It presents bond-level configuration and state followed by per-slave details using the kernel `seq_file` API.

## Important APIs/data structures
The main seq callbacks are `bond_info_seq_start()`, `bond_info_seq_next()`, `bond_info_seq_stop()`, and `bond_info_seq_show()`. Formatting is split between `bond_info_show_master()` for the bond and `bond_info_show_slave()` for each `struct slave`.

Externally visible lifecycle helpers are `bond_create_proc_entry()`, `bond_remove_proc_entry()`, `bond_create_proc_dir()`, and `bond_destroy_proc_dir()`. The file uses `struct bonding`, `struct bond_net`, `struct slave`, `struct ad_info`, `struct port`, and `struct aggregator`.

## Control flow
When users read a proc entry, `seq_file` starts with `SEQ_START_TOKEN`, prints the driver version and master summary, then iterates slaves under `rcu_read_lock()`. Slave iteration is RCU-based via `bond_for_each_slave_rcu()` and returns one slave per sequence position.

The master summary prints mode, fail-over MAC mode, transmit hash policy, primary and active slave state, carrier/MII timing, ARP and IPv6 NS target lists, and 802.3ad summary data. The slave summary prints interface name, link state, speed, duplex, link failure count, permanent hardware address, queue id, and 802.3ad aggregator/churn/LACP details when applicable.

## Dependencies
This file depends on procfs, `seq_file`, network namespaces, RCU, bonding core helpers, and 802.3ad helpers. Some LACP details are gated by `capable(CAP_NET_ADMIN)`. IPv6 NS target output is compiled only when `CONFIG_IPV6` is enabled.

## Integration points
The proc directory is namespace-specific through `struct bond_net` and `net_generic()`. Bond device registration calls `bond_create_proc_entry()`, teardown calls `bond_remove_proc_entry()`, and bonding namespace setup/exit uses the directory helpers. It also consumes option value names from `bond_options.c` via `bond_opt_get_val()`.

## Risks
This is read-only but concurrency-sensitive: it dereferences bond and slave state while relying on RCU and stable proc entry data. Output is an established user ABI, so wording, ordering, and conditional visibility are compatibility-sensitive. 802.3ad pointers must be dereferenced with RCU discipline to avoid stale aggregator access.

## Test/build signals
Build signals include successful bonding builds with procfs, IPv6 enabled/disabled, and 802.3ad support. Runtime signals are visible by creating bonds in different modes, enslaving interfaces, toggling MII/ARP monitoring, configuring 802.3ad, and reading `/proc/net/bonding/<bond>` as privileged and unprivileged users.
