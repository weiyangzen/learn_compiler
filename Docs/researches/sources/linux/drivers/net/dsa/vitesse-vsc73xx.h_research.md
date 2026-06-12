# Research: sources/linux/drivers/net/dsa/vitesse-vsc73xx.h

## Purpose

This header defines the shared state and transport abstraction for Vitesse VSC73xx DSA drivers. It lets SPI and platform bus frontends embed/fill a common `struct vsc73xx`, while the core driver owns switch behavior, VLAN/FDB state, GPIO registration, and DSA lifecycle.

## Important APIs/Data Structures

- `VSC73XX_MAX_NUM_PORTS` is 8, reflecting the largest supported chip and leaving room for invalid holes such as port 5 on 5+1 devices.
- `struct vsc73xx_portinfo` stores VLAN-filtering and tag_8021q PVID values plus configured flags.
- `struct vsc73xx` stores device, optional reset GPIO, DSA switch pointer, GPIO chip, chip ID, flow-control MAC address, transport ops, bus-private pointer, per-port VLAN state, VLAN list, and FDB mutex.
- `struct vsc73xx_ops` declares transport-specific `.read` and `.write` operations.
- `struct vsc73xx_bridge_vlan` stores the driver's software VLAN table copy with port membership and untagged bitmaps.
- Exported functions are `vsc73xx_is_addr_valid()`, `vsc73xx_probe()`, `vsc73xx_remove()`, and `vsc73xx_shutdown()`.

## Control Flow

- Bus drivers allocate their frontend struct, initialize the embedded `struct vsc73xx`, set `.dev`, `.priv`, and `.ops`, then call `vsc73xx_probe()`.
- Core code uses `vsc->ops` for all hardware register I/O, so transport-specific code stays isolated.
- Remove and shutdown from each bus frontend delegate to the exported core helpers declared here.

## Dependencies

- Includes Linux device, Ethernet address, and GPIO driver headers.
- Depends on DSA-facing types such as `struct dsa_switch`, and on Linux list/mutex types through included kernel headers.
- The core implementation supplies the exported functions and consumes all structs declared here.

## Integration Points

- `vitesse-vsc73xx-core.c` is the only file that should implement common switch behavior using these declarations.
- `vitesse-vsc73xx-platform.c` and `vitesse-vsc73xx-spi.c` are bus frontends that include this header and supply `struct vsc73xx_ops`.
- DSA, GPIO, phylink, bridge VLAN, and FDB integration all hang from fields in `struct vsc73xx`.

## Risks

- `VSC73XX_MAX_NUM_PORTS` includes invalid ports for some chips, so core users must validate port/subblock access.
- The transport callbacks do not include locking requirements; frontends must provide their own serialization if needed.
- VLAN state is partly in software lists and partly in per-port fields, so lifetime and initialization order matter.
- Changing `struct vsc73xx` affects both transport modules and the core module ABI.

## Test/Build Signals

- Build signal: both SPI and platform drivers should compile against this header and link with the core.
- Probe signal: frontend initialization must set `dev`, `priv`, and `ops` before calling `vsc73xx_probe()`.
- Runtime signal: core code should be able to register DSA and GPIO state using only the transport abstraction exposed here.

