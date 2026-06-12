# Research: sources/linux/net/Makefile

## Purpose
`net/Makefile` maps networking Kconfig symbols to object files and subsystem directories. It is the build entry point for Linux networking code under `net/`.

## Important APIs and Data Structures
The important build variables are `obj-y` and `obj-$(CONFIG_...)`. Always-built networking directories include `core/`, `ethernet/`, `802/`, `sched/`, `netlink/`, `bpf/`, `ethtool/`, `dsa/`, and conditionally `ipv6/` through an unconditional line in this snapshot.

Relevant work-item gates include `obj-$(CONFIG_ATALK) += appletalk/`, `obj-$(CONFIG_ATM) += atm/`, and `obj-$(CONFIG_NET_9P) += 9p/`.

## Control Flow
Kbuild expands enabled `obj-*` entries into either built-in objects or modules depending on symbol value. The file includes an ordering note that LLC must be linked before `net/802/`. VLAN has a special `ifneq ($(CONFIG_VLAN_8021Q),)` block that forces `8021q/` into `obj-y` when the symbol is set.

## Dependencies
This file depends on Kconfig symbols resolved by `net/Kconfig` and subsystem Kconfig files. The actual source files are pulled in by each subdirectory Makefile.

## Integration Points
Top-level kernel builds enter this file to include networking. Appletalk and ATM subdirectory Makefiles then decide the composite objects for `appletalk.o` and `atm.o`; 9P is included through `CONFIG_NET_9P`.

## Risks
Changing directory ordering can affect link order and init ordering. Mis-gating a directory can compile code without its Kconfig dependencies or omit modules even when users select features.

## Test and Build Signals
Build signals include `make olddefconfig`, `make net/`, and matrix builds with `CONFIG_ATALK`, `CONFIG_ATM`, and `CONFIG_NET_9P` as built-in and module where supported. Link errors here often indicate missing dependency ordering or stale object lists.
