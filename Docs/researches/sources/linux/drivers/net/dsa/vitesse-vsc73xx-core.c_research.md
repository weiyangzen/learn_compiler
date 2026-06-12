# Research: sources/linux/drivers/net/dsa/vitesse-vsc73xx-core.c

## Purpose

This file is the shared DSA core for Vitesse VSC7385/VSC7388/VSC7395/VSC7398 switches. It abstracts register access behind transport ops, detects and initializes the chip, registers the DSA switch and GPIO controller, manages phylink/MAC/MDIO behavior, implements VLAN and tag_8021q integration, manages FDB entries, exposes ethtool counters, and handles reset/remove/shutdown.

## Important APIs/Data Structures

- `vsc73xx_probe()`, `vsc73xx_remove()`, and `vsc73xx_shutdown()` are exported to bus-specific platform/SPI frontends.
- `vsc73xx_is_addr_valid()` validates block/subblock addressing for bus frontends.
- `struct vsc73xx` is the central state object declared in the header and filled by bus drivers.
- `struct vsc73xx_ops` provides transport-specific `.read` and `.write` callbacks used by `vsc73xx_read()`, `vsc73xx_write()`, and `vsc73xx_update_bits()`.
- DSA callbacks are collected in `vsc73xx_ds_ops`, including setup/teardown, internal MDIO read/write, phylink, port enable/disable, bridge flags, STP state, VLAN add/delete/filtering, tag_8021q VLAN add/delete, MTU, FDB add/delete/dump, and ethtool stats.
- VLAN software state uses `struct vsc73xx_bridge_vlan` and per-port `struct vsc73xx_portinfo`.
- FDB code uses a local `struct vsc73xx_fdb`, hardware hash calculation, bucket scanning, and `vsc->fdb_lock`.
- GPIO support is exposed through `vsc73xx_gpio_probe()` and four GPIO callbacks backed by the system GPIO register.

## Control Flow

- A bus frontend allocates/fills `struct vsc73xx` with device, private transport state, and ops, then calls `vsc73xx_probe()`.
- Probe obtains optional reset GPIO, detects the chip and iCPU state, initializes the FDB mutex and random flow-control MAC, allocates a DSA switch, registers it, and then registers the GPIO chip.
- DSA setup resets the switch, initializes memories, clears MAC/VLAN tables, configures buffer and RGMII delay settings, releases PHY reset, clears all VLAN entries, initializes the VLAN list, and registers tag_8021q.
- Phylink port enable initializes the MAC and commits VLAN settings; link-up configures speed/duplex/interface, flow control, random seed, MTU-related bits, arbiter forwarding, and RX/TX enable.
- VLAN operations maintain a software VLAN list, protect the tag_8021q reserved range, update PVID/untagged state, commit hardware port VLAN behavior, and write hardware VLAN table port maps.
- FDB add/delete/dump calculate the hardware hash, read bucket rows, and issue analyzer MAC table commands while holding `fdb_lock`.

## Dependencies

- Relies on bus-specific read/write implementations from `vitesse-vsc73xx-platform.c` and `vitesse-vsc73xx-spi.c`.
- Uses Linux DSA, tag_8021q, phylink, switchdev VLAN/FDB, GPIO, reset GPIO, random Ethernet address, polling, and ethtool APIs.
- Depends on register offsets and bit definitions defined in this file and shared declarations in `vitesse-vsc73xx.h`.
- Uses device tree properties on the CPU port for RGMII TX/RX internal delay settings.

## Integration Points

- Platform and SPI drivers share this core by filling `struct vsc73xx_ops`.
- DSA core calls `vsc73xx_ds_ops` for switch behavior and tag_8021q management.
- Phylink calls MAC callbacks for CPU and user port configuration.
- The GPIO subsystem sees four sleepable GPIOs after `vsc73xx_gpio_probe()`.
- Linux bridge and switchdev VLAN/FDB operations drive VLAN table, source masks, learning mask, and MAC table updates.

## Risks

- Register programming sequences include hardware-specific delays and magic initialization values; shortening or reordering them can make the switch fail to initialize.
- VSC7385/VSC7395 5+1 port maps skip port 5, while the driver allocates eight ports, so loops must avoid invalid subblocks.
- VLAN behavior is tightly coupled to tag_8021q source-port identification; accepting reserved VLANs or committing the wrong PVID mode breaks standalone/bridge traffic.
- Hardware supports limited untagged modes, so VLAN add rejects configurations Linux bridges may otherwise express.
- FDB buckets can overflow and MAC table operations rely on polling for command idle state; timeout handling is important.
- Reset GPIO handling assumes the bus frontend left the device reachable and that reset can recover `-EAGAIN` detect states.

## Test/Build Signals

- Build signal: the core must link with both SPI and platform modules through exported symbols.
- Probe signal: logs should identify a supported VSC chip ID and iCPU-disabled state before DSA registration.
- DSA signal: `dsa_tag_8021q_register()` should succeed during setup and unregister during teardown.
- VLAN/FDB signal: bridge VLAN add/delete, reserved VLAN rejection, FDB add/delete/dump, and STP state changes should update hardware tables without polling timeouts.
- Phylink signal: ports should enter reset on link down and enable RX/TX with correct speed/duplex on link up.

