# Research: sources/linux/security/selinux/initcalls.c

## Purpose

This file centralizes SELinux subsystem initialization that is registered as the SELinux LSM device initcall. It invokes selinuxfs, network labeling caches, netlink notification support, and optional InfiniBand/netfilter initialization in a fixed order.

## Important APIs/Data Structures

- `selinux_initcall()` is the only function in the file and returns the first nonzero initialization error while still attempting later init steps.
- Called init functions include `init_sel_fs()`, `sel_netport_init()`, `sel_netnode_init()`, `sel_netif_init()`, `sel_netlink_init()`, and conditional `sel_ib_pkey_init()` and `selinux_nf_ip_init()`.

## Control Flow

`selinux_initcall()` initializes `rc` and `rc_tmp` to zero, calls each subsystem init function, and preserves the first failure in `rc`. The sequence still continues after failures so independent subsystems can perform any possible setup. Optional blocks are compiled only when their feature config is enabled.

## Dependencies

The file depends on `initcalls.h` for the per-subsystem init declarations and on build-time configuration for InfiniBand and netfilter branches.

## Integration Points

This function is referenced by the SELinux LSM definition as the device initcall. It binds policy-facing selinuxfs, netlink notifications, and network cache infrastructure into the kernel boot sequence.

## Risks

Because later initialization continues after an earlier failure, a partially initialized SELinux environment is possible; callers must rely on each subsystem's own enabled checks and error handling. Init order matters: selinuxfs is established before network caches, and netlink setup comes after network cache setup.

## Test/Build Signals

Boot logs should show no SELinux init failures or panics. Build matrix signals include successful compilation with and without `CONFIG_SECURITY_INFINIBAND` and `CONFIG_NETFILTER`. Runtime signals include mounted selinuxfs, initialized netnode/netport/netif caches, and working SELinux netlink notifications.
