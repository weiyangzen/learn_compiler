# Research: sources/linux/net/netlink/Makefile

## Purpose
`netlink/Makefile` defines which objects make up the kernel netlink socket support in this directory.

## Important APIs/Data Structures
- `obj-y := af_netlink.o genetlink.o policy.o` builds core netlink, generic netlink, and netlink policy support unconditionally.
- `obj-$(CONFIG_NETLINK_DIAG) += netlink_diag.o` conditionally builds diagnostic support.
- `netlink_diag-y := diag.o` maps the diagnostic composite object to `diag.o`.

## Control Flow
This is build-system control flow. The unconditional object list is always linked into the netlink subsystem, while diagnostic support follows the Kconfig value.

## Dependencies
It depends on Kbuild conventions and on `CONFIG_NETLINK_DIAG` from the adjacent Kconfig file.

## Integration Points
Generic netlink built here is required by the NetLabel generic netlink families researched in the NetLabel files. The diagnostic object integrates with netlink socket monitoring when enabled.

## Risks
Removing `genetlink.o` or `policy.o` would break subsystems that register generic netlink families or rely on netlink policy validation. Diagnostic support is optional and must match Kconfig expectations for built-in versus module builds.

## Test/Build Signals
A normal net build should compile `af_netlink.o`, `genetlink.o`, and `policy.o`. Enabling `CONFIG_NETLINK_DIAG` should additionally compile `diag.o` into `netlink_diag.o`.
