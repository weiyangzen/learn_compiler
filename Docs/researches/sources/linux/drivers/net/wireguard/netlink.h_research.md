# Research: sources/linux/drivers/net/wireguard/netlink.h

## Purpose
This small header exposes WireGuard generic-netlink registration and unregistration to the module entry point.

## Important APIs/Data Structures
- `wg_genetlink_init()` registers the WireGuard generic-netlink family.
- `wg_genetlink_uninit()` unregisters it.

## Control Flow
The header has no runtime flow. `main.c` calls the functions declared here during module init and exit; `netlink.c` provides the definitions.

## Dependencies
It has only include guards and function declarations, keeping consumers independent of generic-netlink internals.

## Integration Points
- Included by `main.c`.
- Definitions in `netlink.c` bind these declarations to the generated WireGuard netlink operation table.

## Risks
- Misdeclaring init/exit prototypes would break module lifecycle linkage.
- The sparse interface is intentional; exposing more internals here would unnecessarily couple module init code to netlink implementation details.

## Test/Build Signals
- Compile/link catches missing definitions.
- Module load/unload and generic-netlink family visibility test the lifecycle behavior.
