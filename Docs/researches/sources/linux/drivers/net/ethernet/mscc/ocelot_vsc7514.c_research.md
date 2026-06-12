# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_vsc7514.c

## Purpose

`ocelot_vsc7514.c` is the platform driver for the VSC7514 Ocelot switch. It maps device-tree resources into Ocelot targets, initializes chip-specific register metadata, configures ports, requests extraction/PTP interrupts, starts optional FDMA support, registers devlink/switchdev/netdevice notifiers, and tears all of that down on remove.

## Important APIs/data structures

- `ocelot_chip_init()` wires `vsc7514_regmap`, `vsc7514_regfields`, `ocelot_ops`, MAC table size, PLL setup, and base MAC initialization.
- `ocelot_xtr_irq_handler()` drains CPU extraction group 0 and submits received SKBs to the network stack.
- `ocelot_ptp_rdy_irq_handler()` handles ready TX timestamp notifications.
- `mscc_ocelot_init_ports()` allocates per-port and devlink-port arrays, maps `portN` resources, initializes devlink ports, and probes physical ports.
- `mscc_ocelot_probe()` is the main platform probe routine.
- `mscc_ocelot_remove()` unwinds FDMA, devlink, PTP, ports, Ocelot core state, and notifiers.

## Control flow

- Probe allocates a devlink-backed `struct ocelot`, maps named register targets (`sys`, `rew`, `qsys`, `ana`, `qs`, `s0`, `s1`, `s2`, and optional `ptp`/`fdma`), looks up the HSIO syscon, and initializes chip metadata.
- It requests the frame extraction IRQ and optional PTP ready IRQ, reads `ethernet-ports` from device tree, assigns VSC7514 VCAP properties and policer range, and calls `ocelot_init()`.
- Port initialization walks available child nodes, validates `reg`, maps the matching `portN` resource, registers a physical devlink port, and probes the netdev/phylink port. Missing ports are represented as unused devlink ports.
- After ports are ready, optional FDMA is started, shared-buffer devlink support and PTP timestamping are initialized, notifiers are registered, and devlink is registered.
- Remove performs the reverse order sufficiently to stop DMA/PTP/devlink/ports/core state and release the devlink object.

## Dependencies

- Depends on platform resources and device tree compatible `mscc,vsc7514-switch`.
- Uses Ocelot core APIs from `<soc/mscc/ocelot.h>`, VCAP definitions, and VSC7514 register tables.
- Integrates with Linux devlink, switchdev, netdevice notifier, phylink, regmap/syscon, IRQ, PTP, and optional FDMA infrastructure.
- Uses local `"ocelot.h"` and `"ocelot_fdma.h"`.

## Integration points

- Supplies `struct ocelot_ops` callbacks for reset, watermark encoding/decoding, stats, and netdev/port translation.
- Provides the platform-specific VCAP policer base and maximum used by `ocelot_vcap.c`.
- Port child nodes connect this switch core to per-port netdev/phylink setup.
- PTP integration uses `ocelot_ptp_clock_info` callbacks implemented elsewhere in the Ocelot driver.

## Risks

- Resource-name mismatches in device tree cause target or port mapping failures.
- Optional target handling must stay aligned with code paths that dereference `ocelot->targets[PTP]` or `ocelot->targets[FDMA]`.
- Error unwinding must not leak devlink ports or OF node references.
- The local source contains duplicate `devlink_ports_registered` updates, which should be treated as a review/build cleanliness signal even if behavior is mostly idempotent.
- Notifier registration order and remove order matter because callbacks can reference Ocelot state.

## Test/build signals

- Build should include platform driver, Ocelot core, VSC7514 register tables, devlink, switchdev, and optional PTP/FDMA paths.
- Probe logs should reach `"Ocelot switch probed"` after target maps, IRQs, ports, `ocelot_init()`, and devlink registration succeed.
- Runtime validation should test CPU-port frame extraction, per-port link bring-up, devlink port visibility, TC/VCAP setup, PTP timestamp readiness when available, and removal/reprobe.
