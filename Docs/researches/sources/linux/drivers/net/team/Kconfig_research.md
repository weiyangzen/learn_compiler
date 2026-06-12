# Research: sources/linux/drivers/net/team/Kconfig

## Purpose
This Kconfig file exposes the Ethernet team driver and its selectable transmit modes. It lets kernel builders enable the core team virtual network device and choose whether broadcast, round-robin, random, active-backup, and load-balance modes are built in, modular, or omitted.

## Important APIs/data structures
The configuration symbols are `NET_TEAM`, `NET_TEAM_MODE_BROADCAST`, `NET_TEAM_MODE_ROUNDROBIN`, `NET_TEAM_MODE_RANDOM`, `NET_TEAM_MODE_ACTIVEBACKUP`, and `NET_TEAM_MODE_LOADBALANCE`. Each mode symbol is `tristate` and depends on `NET_TEAM`.

The help text documents userspace creation through `ip link add ... type team` and names the modules produced by modular builds: `team`, `team_mode_broadcast`, `team_mode_roundrobin`, `team_mode_random`, `team_mode_activebackup`, and `team_mode_loadbalance`.

## Control flow
The top-level `menuconfig NET_TEAM` gates all mode choices. If `NET_TEAM` is disabled, the nested mode prompts are not visible. If enabled, each mode can be selected independently and compiled according to its tristate value.

There is no runtime control flow in this file; it drives build-time inclusion consumed by the team Makefile.

## Dependencies
The only explicit dependencies are mode-to-core dependencies on `NET_TEAM`. The driver itself implicitly depends on the networking stack, rtnetlink, and generic netlink through the C files selected by these symbols, but those are not expressed here.

## Integration points
This file integrates with `drivers/net/team/Makefile`, which maps each symbol to `team.o` or a mode object. It also integrates with userspace expectations by documenting the iproute2 command form and module names used for autoloading team modes.

## Risks
Because the mode symbols are independent, configurations can build the core team driver without any optional mode modules. That is valid but may surprise userspace trying to select a missing mode. Help text and module names must remain aligned with the actual Makefile targets and `MODULE_ALIAS_TEAM_MODE()` strings.

Dependency changes here affect build coverage. Missing dependencies can allow invalid compile combinations, while over-restrictive dependencies can hide valid team functionality.

## Test/build signals
Build matrix checks should cover `NET_TEAM=n`, built-in core with built-in modes, modular core with modular modes, and core enabled with individual modes disabled. Menu visibility should show mode prompts only under `NET_TEAM`. Runtime smoke signals are successful `ip link add ... type team` for the core and mode selection only when the corresponding module is available.
