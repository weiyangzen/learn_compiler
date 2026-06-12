# Research: sources/linux/drivers/net/wireguard/Makefile

## Purpose
This Makefile declares how the WireGuard kernel module is built from its component object files and sets per-directory compiler flags.

## Important APIs/data structures
`ccflags-y` defines `pr_fmt` so WireGuard logs are prefixed with the module name. `ccflags-$(CONFIG_WIREGUARD_DEBUG)` adds `-DDEBUG` when debug config is enabled. `wireguard-y` lists all objects linked into `wireguard.o`, including `allowedips.o`, `ratelimiter.o`, `cookie.o`, and generated netlink support. `obj-$(CONFIG_WIREGUARD)` controls module/object inclusion.

## Control flow
There is no runtime control flow. Kbuild evaluates the variables to decide whether to build WireGuard and which objects to link.

## Dependencies
The file depends on Linux Kbuild conventions and on the presence of the listed source/generated object files in the WireGuard directory.

## Integration points
It integrates the WireGuard driver with the kernel configuration symbol `CONFIG_WIREGUARD`. The debug flag affects code paths guarded by `DEBUG`, including self-test declarations in related headers.

## Risks
Missing any required object from `wireguard-y` would cause link failures or incomplete driver behavior. Generated netlink objects must be produced by the broader build. Changing `pr_fmt` affects log formatting across all WireGuard sources.

## Test/build signals
Signals include `CONFIG_WIREGUARD=y/m` producing `wireguard.o`, debug builds defining `DEBUG`, and successful linkage of all listed object files.
