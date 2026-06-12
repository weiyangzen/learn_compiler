# Research: sources/linux/drivers/net/team/Makefile

## Purpose
This Makefile maps team driver Kconfig symbols to kernel objects. It builds the core `team` module from core and generated netlink sources, and builds each optional team mode as a separate object when its Kconfig symbol is enabled.

## Important APIs/data structures
The key build variables are `team-y := team_core.o team_nl.o`, `obj-$(CONFIG_NET_TEAM) += team.o`, and one `obj-*` line for each mode: `team_mode_broadcast.o`, `team_mode_roundrobin.o`, `team_mode_random.o`, `team_mode_activebackup.o`, and `team_mode_loadbalance.o`.

There are no C data structures here; the file defines build composition.

## Control flow
Kbuild first decides whether `team.o` is part of the build from `CONFIG_NET_TEAM`. If it is, `team.o` is linked from `team_core.o` and `team_nl.o`. Each enabled mode symbol adds its own standalone object to the build as built-in or module according to the symbol value.

## Dependencies
The Makefile depends on the symbols defined in `Kconfig` and the listed source files being present in the same directory. It also depends on generated netlink declarations in `team_nl.c` staying link-compatible with functions implemented in `team_core.c`.

## Integration points
The resulting `team` object supplies the rtnetlink and generic-netlink core. Mode objects integrate with the core at runtime by calling `team_mode_register()` from their module init functions and unregistering on exit.

## Risks
If `team-y` omits `team_nl.o`, the generic netlink family in `team_core.c` will not link because `team_nl_ops` and policies are declared externally. If mode object names drift from Kconfig help text or module aliases, module autoloading and documentation become inconsistent.

## Test/build signals
Useful build signals are successful `CONFIG_NET_TEAM=y/m` links, mode modules compiling independently, and no unresolved references between `team_core.o` and `team_nl.o`. A quick runtime signal is that loading `team` plus a mode module makes the corresponding team mode selectable from userspace.
