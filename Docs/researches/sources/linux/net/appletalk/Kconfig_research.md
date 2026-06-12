# Research: sources/linux/net/appletalk/Kconfig

## Purpose
`net/appletalk/Kconfig` exposes the legacy AppleTalk protocol stack as a selectable kernel feature.

## Important APIs and Data Structures
The file defines one symbol, `ATALK`, as a tristate option named "Appletalk protocol support". It selects `LLC`, which is required for EtherTalk SNAP/LLC handling.

## Control Flow
When `CONFIG_ATALK` is enabled as built-in or module, the AppleTalk directory is included by the top-level networking Makefile. The help text documents expected userspace pairing with netatalk and notes that module builds produce an `appletalk` module.

## Dependencies
The symbol is sourced from `net/Kconfig` under `if NET`, so networking support is the implicit parent dependency. It directly selects `LLC`.

## Integration Points
`CONFIG_ATALK` drives `net/appletalk/Makefile`, which builds `aarp.o` and `ddp.o`, plus proc/sysctl helpers when enabled. Runtime integration is through PF_APPLETALK socket registration, SNAP clients, and network device notifiers in `ddp.c` and `aarp.c`.

## Risks
Selecting `LLC` is essential for the data-link registration path. Because the protocol is legacy and init-net-only in implementation files, enabling the symbol should not be interpreted as full network namespace support.

## Test and Build Signals
Build signals are successful built-in and module builds of `appletalk.o`, plus expected inclusion of proc/sysctl objects when `CONFIG_PROC_FS` or `CONFIG_SYSCTL` are enabled. Runtime smoke tests include module load and creation of PF_APPLETALK sockets.
