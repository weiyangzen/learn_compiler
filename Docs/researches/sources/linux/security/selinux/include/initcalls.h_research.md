# Research: sources/linux/security/selinux/include/initcalls.h

## Purpose
`initcalls.h` centralizes declarations for SELinux initcall functions spread across SELinux subsystem files. It lets initialization code order filesystem, networking, Infiniband, Netfilter, and top-level SELinux init steps.

## Important APIs/Data Structures
Declared functions are `init_sel_fs()`, `sel_netport_init()`, `sel_netnode_init()`, `sel_netif_init()`, `sel_netlink_init()`, `sel_ib_pkey_init()`, `selinux_nf_ip_init()`, and `selinux_initcall()`. The header defines no data structures.

## Control Flow
The functions declared here are invoked by SELinux initcall registration code outside this header. Most return `int` so boot can fail or panic depending on the caller, while `hooks.c` supplies `selinux_nf_ip_init()` for Netfilter hook registration.

## Dependencies
The header has no external includes beyond its guard and relies on standard C declarations.

## Integration Points
`hooks.c` and `ibpkey.c` include this header for declarations. Other SELinux source files use it to coordinate early and later initialization of selinuxfs and network SID caches.

## Risks
Initialization ordering matters: hooks must be registered early enough to label objects, while caches and selinuxfs must be ready only after their supporting subsystems exist. Missing declarations here can hide initcall drift or cause local prototypes.

## Test/Build Signals
Signals include boot logs for SELinux initialization, successful selinuxfs setup, initialized network SID caches, Infiniband PKey cache initialization, and Netfilter hook registration when configured.
