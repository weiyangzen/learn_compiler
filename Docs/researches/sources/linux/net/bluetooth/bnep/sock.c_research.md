# Research: sources/linux/net/bluetooth/bnep/sock.c

## Purpose
`sock.c` implements the PF_BLUETOOTH/BTPROTO_BNEP socket control plane. It exposes ioctl commands that create, delete, inspect, and query BNEP connections.

## Important APIs/data structures
The module-visible functions are `bnep_sock_init()` and `bnep_sock_cleanup()`. Important local objects are `bnep_sk_list`, `bnep_sock_ops`, `bnep_proto`, and `bnep_sock_family_ops`. The ioctl dispatcher handles `BNEPCONNADD`, `BNEPCONNDEL`, `BNEPGETCONNLIST`, `BNEPGETCONNINFO`, and `BNEPGETSUPPFEAT`.

## Control flow
Socket creation accepts only `SOCK_RAW`, allocates a Bluetooth socket, assigns BNEP proto ops, marks it unconnected, and links it into the BNEP socket list. Ioctl handling copies request data from userspace, performs capability checks for add/delete, looks up the connected socket fd for `BNEPCONNADD`, and delegates session work to `core.c`. On successful connection add, the resolved netdevice name is copied back to userspace. Compat ioctl handling translates the pointer-sized connection list argument.

## Dependencies
It depends on compatibility ioctl helpers, file descriptor lookup, Bluetooth socket helpers from `af_bluetooth.c`, and BNEP core APIs from `bnep.h`.

## Integration points
`core.c` calls `bnep_sock_init()` and `bnep_sock_cleanup()` from BNEP module init/exit. The Bluetooth core routes protocol number `BTPROTO_BNEP` to this socket family after registration. Procfs visibility is installed through `bt_procfs_init()`.

## Risks
The control plane is userspace-facing, so copy_from_user/copy_to_user, fd lifetime, and capability checks are critical. `BNEPCONNADD` transfers ownership of the looked-up socket to the BNEP session on success, while failure paths must call `sockfd_put()`. Compat handling only special-cases the structure with a user pointer.

## Test/build signals
Signals include successful `proto_register()`, `bt_sock_register(BTPROTO_BNEP)`, `/proc/net/bnep` creation, raw BNEP socket creation, permission failures without `CAP_NET_ADMIN`, and clean cleanup on module unload.
