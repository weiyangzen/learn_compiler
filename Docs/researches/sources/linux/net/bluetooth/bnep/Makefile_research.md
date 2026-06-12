# Research: sources/linux/net/bluetooth/bnep/Makefile

## Purpose
The BNEP Makefile defines the BNEP module composition for Kbuild.

## Important APIs/data structures
The build product is `bnep.o`. It is composed of `core.o`, `sock.o`, and `netdev.o`.

## Control flow
Kbuild builds the aggregate BNEP object when `CONFIG_BT_BNEP` is set. The object list establishes that BNEP session/framing logic, socket ioctl control plane, and netdevice operations are linked together.

## Dependencies
It depends on the `CONFIG_BT_BNEP` symbol from `bnep/Kconfig`, which is included by the parent Bluetooth Kconfig. Conditional filter code remains inside the C files and is not reflected in the object list.

## Integration points
The parent Bluetooth Makefile includes the `bnep/` directory when BNEP is enabled. `core.c` owns module init/exit, so the aggregate object must include `sock.o` and `netdev.o` to satisfy its calls to `bnep_sock_init()`, `bnep_sock_cleanup()`, and `bnep_net_setup()`.

## Risks
Removing any component from `bnep-objs` would break either the control plane or data plane. Adding new source files requires updating this object list to avoid unresolved symbols.

## Test/build signals
A BNEP-enabled build should produce `net/bluetooth/bnep/bnep.o` and expose module alias `bt-proto-4` through `core.c`.
