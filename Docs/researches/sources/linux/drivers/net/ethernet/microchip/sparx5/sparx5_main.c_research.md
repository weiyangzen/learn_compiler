# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_main.c

## Purpose

`sparx5_main.c` is the platform-driver entry point and top-level initialization file for the Microchip Sparx5 switch driver. It maps register targets, classifies chip variants, initializes switch-core resources, creates per-port netdev/phylink state, starts shared subsystems, and tears everything down on failure or device removal. It also provides the Sparx5-specific match data, constants, operations table, and device-tree compatible binding used by the platform driver.

## Important APIs and Data Structures

- `is_sparx5()` identifies Sparx5 target chip IDs and separates them from LAN969x-compatible targets that share parts of the driver.
- `sparx5_has_feature()` queries feature bits initialized by `sparx5_init_features()`, currently PSFP and PTP for supported target variants.
- `struct initial_port_config` is a probe-local staging structure for device-tree port number, node pointer, SerDes PHY, and `sparx5_port_config`.
- `struct sparx5_ram_config` pairs a memory initialization register pointer with the bit/value needed to trigger or observe initialization.
- `sparx5_main_iomap[]` maps logical register targets to offsets and resource ranges for Sparx5 silicon.
- `sparx5_regs`, `sparx5_consts`, `sparx5_ops`, and `sparx5_desc` provide the Sparx5 match data consumed through `device_get_match_data()`.
- `mchp_sparx5_driver` registers the platform probe/remove callbacks and the OF match table.

## Control Flow

Probe begins in `mchp_sparx5_probe()`. It validates platform data or an OF node, allocates `struct sparx5`, stores it as platform driver data, initializes the TX lock, reads match data, optionally resets the switch, creates debugfs root state, and locates the `ethernet-ports` child node.

The port pre-scan reads each available child port node into `initial_port_config`: `reg`, `phy-mode`, `microchip,bandwidth`, optional `microchip,sd-sgpio`, optional SerDes PHY for non-RGMII ports, and default port configuration fields such as media, port mode, reset, and power-down state.

After port staging, the driver maps hardware targets through `sparx5_create_targets()`, obtains a base MAC address or creates a random one, reads IRQ numbers by name, reads the chip ID from `GCB_CHIP_ID`, extracts the target chip type, and initializes feature flags.

Core hardware setup then runs in order:

1. `sparx5_init_switchcore()` forces EACL initialization, initializes RAM blocks when the core is not already enabled, clears counters, and enables the switch core.
2. `sparx5_init_coreclock()` selects a supported core clock for the target, programs clock-dependent registers, and updates `sparx5->coreclock`.
3. `sparx5_create_port()` creates each staged netdev, initializes `struct sparx5_port`, calls port init, sets VLAN defaults, configures supported phylink interfaces, creates phylink, and attaches the OF node.
4. PGID, VLAN, board-specific SGPIO, forwarding masks, calendar, QoS, VCAP, MAC table, stats, frame I/O, PTP, netdev registration, and notifier registration are initialized in that sequence.

Failure unwinding uses ordered labels from the failed subsystem back through earlier initialized resources. Remove mirrors the successful probe tail: debugfs removal, notifier unregister, netdev unregister, PTP/frame I/O/stats/MACT/VCAP deinit, and netdev destruction.

## Dependencies

- Linux platform, OF, reset-controller, interrupt, netdevice, phylink, debugfs, and I/O mapping APIs.
- Sparx5 generated register macros and accessors from `sparx5_main_regs.h` and `sparx5_main.h`.
- Port, QoS, VCAP, VLAN, PGID, calendar, stats, frame I/O, PTP, switchdev notifier, and netdev helper APIs declared in `sparx5_main.h` or included Sparx5 headers.
- LAN969x match data is conditionally integrated through `lan969x/lan969x.h` when `CONFIG_LAN969X_SWITCH` is enabled.
- Device-tree properties required by this file include `ethernet-ports`, per-port `reg`, `phy-mode`, `microchip,bandwidth`, optional `microchip,sd-sgpio`, and optional top-level MAC address.

## Integration Points

- The OF match table binds `"microchip,sparx5-switch"` to `sparx5_desc`; LAN969x compatibles can bind to `lan969x_desc` conditionally.
- `sparx5_create_targets()` populates `sparx5->regs[]`, which all `spx5_rd()`, `spx5_wr()`, and `spx5_rmw()` users depend on.
- `sparx5_create_port()` bridges platform discovery to netdev and phylink operation by storing initialized `struct sparx5_port` pointers in `sparx5->ports[]`.
- `sparx5_forwarding_init()` integrates PGID allocation, forwarding masks, CPU-copy PGIDs, CPU FCS recalculation, and queue watermarks before higher-level traffic subsystems start.
- `sparx5_frame_io_init()` chooses FDMA when available and usable, otherwise falls back to register-based extraction/injection through the XTR IRQ path.
- The probe sequence deliberately starts MACT, stats, frame I/O, PTP, netdev registration, and switchdev notifier registration near the end so external networking activity happens after core hardware and port state are ready.

## Risks

- The probe port pre-scan logs some malformed port-node errors and continues. If invalid nodes reduce the number of populated configs, later loops skip `config->node == NULL`, so a device tree can result in fewer created ports than `port_count` without immediate probe failure for every malformed property.
- `sparx5_create_port()` assigns `sparx5->ports[portno]` before `sparx5_port_init()` and phylink creation complete. Error paths rely on later cleanup to handle partially created netdev state.
- `sparx5_create_targets()` assumes the IO map is ordered so each range's first entry can be used to compute the range base; changing the map ordering would affect address derivation.
- Frame I/O fallback depends on IRQ availability and FDMA revision checks. If both FDMA and XTR setup fail, probe fails after several subsystems have already started and must unwind correctly.
- Clock selection is target-specific. Unsupported explicit clock settings for some Sparx5 variants return errors, while LAN969x targets are forced to 328 MHz behavior.
- Remove calls notifier unregister unconditionally. The successful probe path registers notifiers last; partial probe failures use labels and do not call remove, so this is appropriate for normal remove but depends on subsystem init ordering remaining consistent.

## Test and Build Signals

- Build coverage should include the Sparx5 platform driver, generated register definitions, port/phylink support, VCAP, QoS, VLAN/PGID, MACT, stats, frame I/O, and PTP objects referenced by this file.
- Conditional build coverage should include both plain Sparx5 and `CONFIG_LAN969X_SWITCH` because the match table and operation indirection support both.
- Probe diagnostics to watch are `no ethernet-ports child node found`, missing per-port `phy-mode` or `microchip,bandwidth`, missing SerDes on non-RGMII ports, switchcore/coreclock initialization errors, and subsystem-specific init failures.
- Runtime smoke testing should confirm that register target mapping succeeds, chip ID is read correctly, netdevs register for all valid port nodes, phylink interfaces match configured bandwidth, and either FDMA or XTR frame I/O initializes.
- Teardown testing should cover normal module/device removal and injected probe failures after MACT, stats, frame I/O, PTP, and notifier init points to validate unwind ordering.
