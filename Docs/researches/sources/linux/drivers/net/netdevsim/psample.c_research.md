# Research: sources/linux/drivers/net/netdevsim/psample.c

## Purpose
This file provides a netdevsim psample packet generator. It periodically creates synthetic Ethernet/IPv4/UDP packets, attaches configurable psample metadata, and submits them to a psample group for testing userspace sampling consumers.

## Important APIs/Data Structures
The public API is `nsim_dev_psample_init` and `nsim_dev_psample_exit`. `struct nsim_dev_psample` owns the delayed work, debugfs directory, psample group, sampling rate, group number, truncation size, in/out ifindexes, output traffic class, occupancy and latency maxima, and active flag.

## Control Flow
Initialization allocates state, initializes delayed work, creates `psample/` debugfs files with default metadata values, and adds an `enable` control. Enabling looks up a psample group in the devlink namespace, starts delayed work, and marks the generator active. Each work run builds a packet, prepares metadata from current debugfs values, samples the packet, consumes the skb, and reschedules itself. Disabling cancels work and releases the group.

## Dependencies
The file depends on debugfs, devlink namespace lookup, psample APIs, skbuff allocation, Ethernet/IP/UDP header construction, random address/port generation, checksum helpers, and delayed work.

## Integration Points
`nsim_dev` owns `psample` state through the pointer declared in `netdevsim.h`. Tests configure metadata through debugfs and listen on psample netlink groups. Devlink provides the namespace used for `psample_group_get`.

## Risks
The delayed worker reschedules unconditionally, so disable and exit must cancel it before freeing state. `out_tc_occ_max` and `latency_max` are used as bit masks minus one, which behaves best for power-of-two maxima but is only a simulator signal. Enabling twice returns `-EBUSY`, and disabling while inactive returns `-EINVAL`.

## Test/Build Signals
Build coverage requires `CONFIG_PSAMPLE`; otherwise header stubs bypass this file. Runtime tests should enable and disable sampling, vary metadata fields, confirm sampled packet headers and metadata, test invalid group numbers, and remove the device while sampling is active.
