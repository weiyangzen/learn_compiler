# Research: sources/linux/security/smack/Makefile

## Purpose

`Makefile` defines which object files build the Smack LSM composite object.

## Important APIs/Data Structures

- `obj-$(CONFIG_SECURITY_SMACK) := smack.o` builds Smack only when the main Kconfig option is enabled.
- `smack-y := smack_lsm.o smack_access.o smackfs.o` forms the core Smack object list.
- `smack-$(CONFIG_SECURITY_SMACK_NETFILTER) += smack_netfilter.o` adds netfilter integration conditionally.

## Control Flow

Kbuild expands the configuration-dependent object lists, links core Smack sources into `smack.o`, and includes `smack_netfilter.o` only for secmark/netfilter builds.

## Dependencies

The Makefile depends on Kbuild composite object syntax and Kconfig symbols from `security/smack/Kconfig`.

## Integration Points

The object list matches the declarations in `smack.h`: access helpers in `smack_access.c`, hook registration in `smack_lsm.c`, filesystem interface in `smackfs.c`, and optional netfilter initialization in `smack_netfilter.c`.

## Risks

Adding a source file without updating this list leaves code unbuilt. Including optional networking code unconditionally would break configurations without the required netfilter dependencies. Removing `smack_access.o` would break exported helpers used by the LSM hooks.

## Test/Build Signals

Build signals are successful `CONFIG_SECURITY_SMACK=y` builds with and without `CONFIG_SECURITY_SMACK_NETFILTER`. Link signals include no unresolved references to access helpers, smackfs initialization, or netfilter initialization stubs.
