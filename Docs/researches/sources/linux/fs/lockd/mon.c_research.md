# Research: sources/linux/fs/lockd/mon.c

## Purpose
`mon.c` implements lockd's client for the Network Status Monitor (NSM/statd) service. It creates and caches NSM handles, sends monitor/unmonitor RPCs, decodes NSM replies, and maps reboot notifications back to monitored peers.

## Important APIs/Data Structures
Internal RPC payloads are `struct nsm_args` and `struct nsm_res`. Public lockd-facing APIs are `nsm_monitor()`, `nsm_unmonitor()`, `nsm_get_handle()`, `nsm_reboot_lookup()`, and `nsm_release()`. `struct nsm_handle` is declared in `lockd.h` and stores names, peer address, refcount, private reboot token, monitor state, and an address display buffer.

The file also defines the NSM SUNRPC program table `nsm_program`, version 1 descriptor, and XDR helpers for SM_MON, SM_UNMON, SM_STAT_RES, and SM_STAT.

## Control Flow
`nsm_get_handle()` searches a per-net namespace handle list by hostname, address, or private token; if none exists it allocates a handle, initializes names/address/private data, and links it. `nsm_monitor()` skips already monitored hosts, sends SM_MON through `nsm_mon_unmon()`, marks the handle monitored on success, and stores returned state. `nsm_unmonitor()` sends SM_UNMON unless the handle is sticky or unmonitored. `nsm_reboot_lookup()` uses decoded reboot notification data to locate the matching handle for host recovery.

`nsm_create()` makes a local RPC client to statd. `nsm_mon_unmon()` prepares arguments from the handle and host identity, calls statd, then shuts down the temporary RPC client.

## Dependencies
This file depends on SUNRPC client and XDR APIs, lockd network namespace lists from `netns.h`, host state from `lockd.h`, address formatting/comparison helpers, and global NSM settings such as `nsm_use_hostnames` and `nsm_local_state`.

## Integration Points
`host.c` calls `nsm_get_handle()`, `nsm_release()`, and `nsm_reboot_lookup()`. `clntproc.c` calls `nsm_monitor()` before remote locks. Host destruction calls `nsm_unmonitor()`. Server reboot notifications decoded elsewhere are matched here before `nlm_host_rebooted()` updates host state.

## Risks
NSM identity matching is subtle because it can use hostname, address, or private token, and behavior changes with `nsm_use_hostnames`. Monitor/unmonitor RPC failures affect reclaim correctness. Handles are shared by hosts with the same address and must be refcounted correctly. Sticky handles must not be unmonitored accidentally.

## Test/Build Signals
Signals include lock acquisition causing statd monitor calls, unmount/host destruction causing unmonitor calls, peer reboot notification lookup, hostname-vs-address monitor modes, network namespace separation of handle lists, and XDR decode tests for malformed NSM responses.
