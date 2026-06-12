# Research: sources/linux/drivers/net/phy/phy_device.c

## Purpose
`phy_device.c` owns PHY device lifecycle and the generic PHY driver implementation. It creates and registers `struct phy_device` objects, probes Clause 22 and Clause 45 IDs, matches/binds PHY drivers, attaches PHYs to netdevs, handles suspend/resume, initializes features and EEE policy, manages fixups, ports, SFP integration, LEDs, sysfs attributes, ethtool PHY ops registration, and phylib module init/exit.

## Important APIs/Data Structures
- `struct phy_device`: allocated in `phy_device_create()`, registered on the MDIO bus, probed by `phy_probe()`, attached to a netdev, and later detached/removed.
- `struct phy_driver`: driver callbacks and metadata registered with `phy_drivers_register()`.
- `struct phy_fixup`: global fixup entries matched by bus id or PHY UID.
- Feature masks: `phy_basic_features`, `phy_basic_t1_features`, `phy_basic_t1s_p2mp_features`, `phy_gbit_features`, `phy_gbit_fibre_features`, `phy_10gbit_features`, `phy_eee_cap1_features`, and `phy_eee_cap2_features`.
- Generic driver helpers include `genphy_read_abilities()`, `genphy_config_aneg()` via `__genphy_config_aneg()`, `genphy_read_status()`, `genphy_update_link()`, `genphy_suspend()`, `genphy_resume()`, and `genphy_loopback()`.
- Public lifecycle APIs include `get_phy_device()`, `phy_device_register()`, `phy_device_remove()`, `phy_connect()`, `phy_connect_direct()`, `phy_attach_direct()`, `phy_disconnect()`, `phy_detach()`, `phy_suspend()`, and `phy_resume()`.

## Control Flow
Initialization starts in `phy_init()`: register MDIO class and bus, install ethtool PHY ops and phylib stubs, initialize link capability tables and feature masks, then register generic Clause 45 and Clause 22 PHY drivers.

Bus probing calls `get_phy_device()`, which reads Clause 22 or Clause 45 IDs, handles the zero Clause 22 ID fallback to Clause 45 probing, then allocates a fully initialized `phy_device`. `phy_device_register()` registers the MDIO device, deasserts reset, runs fixups, and adds the device to the driver core.

Driver binding reaches `phy_probe()`. It sets `phydev->drv`, disables unsupported interrupts, calls the driver's probe, discovers supported features from static masks, driver callbacks, Clause 45 PMA, or generic Clause 22 registers, applies OF max-speed and EEE-broken policy, sets up ports/SFP, initializes advertising and EEE state, sets default pause support, registers LED triggers, and optionally registers OF-described LEDs.

Attachment flows through `phy_attach_direct()`. It takes bus and device references, binds the generic driver if no specific driver is present, rejects already-attached PHYs, links the PHY to the netdev and link topology, creates sysfs links when possible, applies interface/dev flags, initializes hardware, resumes the PHY, and adds a PM device link if the MDIO parent differs from the MAC parent. `phy_detach()` reverses this, including topology/sysfs cleanup, timestamp provider cleanup, suspend, driver/module reference release, reset assertion, and bus owner release.

Generic PHY runtime helpers program MII advertisement registers, master/slave control, BMCR forced settings, link partner advertisement, link state, fixed-speed status, loopback, pause advertisement, EEE policy, and internal delay/property helpers.

## Dependencies
- Kernel driver core, MDIO bus, MII registers, ethtool, netdevice, SFP, PTP timestamping, OF/ACPI fwnode, PSE control, LED class, runtime PM, rtnetlink, and module infrastructure.
- Local `phy-caps.h` and `phylib-internal.h`.
- Neighbor files provide state machine and ethtool operations (`phy.c`), LED triggers (`phy_led_triggers.c`), topology (`phy_link_topology.c`), ports (`phy_port.c`), and core helpers (`phy-core.c`).

## Integration Points
- MAC drivers use `phy_connect*()`/`phy_attach_direct()` and then `phy_start()`/`phy_stop()` from `phy.c`.
- PHY drivers register arrays through `phy_drivers_register()` and supply `struct phy_driver` callbacks.
- MDIO bus scanning creates and registers devices through this file.
- Ettool PHY operations are installed globally and delegate to functions in `phy.c`.
- SFP integration attaches upstream ops and adds inserted module PHYs to the link topology.
- Device tree supplies PHY IDs, max-speed, timing role, LED nodes, MDI port descriptions, package nodes, and internal delay properties.

## Risks
- Attach/detach paths are reference-count and module-ref sensitive; missed cleanup can leak devices or unload active bus/driver modules.
- Generic-driver binding is manual when no driver exists, so probe/bind/unbind error paths must stay balanced.
- `phy_probe()` performs many independent setup steps; failure must unregister LED triggers, reassert reset, and avoid leaving partially created ports or LEDs.
- Suspend logic must account for WoL, MAC-managed PM, IRQ deferral, and state-machine stopping to avoid deadlocks or lost wake events.
- Port and SFP setup can narrow `phydev->supported`; incorrect firmware or driver port callbacks can hide valid link modes.

## Test/Build Signals
- Build coverage should include OF_MDIO, ACPI/fwnode, PHYLIB_LEDS, LED triggers, SFP, PM sleep, PTP timestamping, and module builds.
- Runtime signals include sysfs PHY attributes, attached PHY info logs, fixup flags, link topology entries, LED class devices, and module autoload attempts.
- Strong tests cover C22/C45 probing, generic-driver fallback, driver registration rollback, attach/detach cleanup, OF port/LED parsing, SFP insertion/removal, suspend/resume with WoL and IRQs, and generic autoneg/read-status behavior.
