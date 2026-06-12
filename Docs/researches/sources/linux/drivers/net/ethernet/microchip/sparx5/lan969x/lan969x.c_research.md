# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/lan969x/lan969x.c

## Purpose
This file defines LAN969x chip integration data for the common Sparx5 driver. It provides register target mappings, constants, scheduler/leak-bucket parameters, port mapping helpers, PTP IRQ handling, operation callbacks, and the exported `lan969x_desc` match descriptor.

## Important APIs/Data Structures
- `lan969x_main_iomap[]` maps target IDs to register offsets and I/O ranges.
- `lan969x_sdlb_groups[]` and `lan969x_hsch_max_group_rate[]` define shaping/leak-rate parameters.
- `lan969x_regs` binds generated register layout arrays from `lan969x_regs.c`.
- `lan969x_consts` describes port counts, resource counts, buffer size, VCAP metadata, and hardware limits.
- `lan969x_ops` installs LAN969x-specific callbacks for port classification, device mapping, muxing, PTP IRQ, DSM calendar, RGMII, and FDMA.
- `lan969x_desc` is the exported match data consumed by probe/device matching.

## Control Flow
Probe-time common Sparx5 code receives `lan969x_desc`, maps register targets with `lan969x_main_iomap`, uses `lan969x_consts` for resource sizing, and dispatches chip-specific decisions through `lan969x_ops`. Port helpers map logical port numbers to device instances and device-mode bits. QSGMII muxing is enabled when requested by `lan969x_port_mux_set()`.

The PTP IRQ handler drains the two-step timestamp FIFO, matches hardware timestamp IDs against queued transmit skbs on the relevant port, computes the hardware timestamp, reports it to the skb, and frees the skb.

## Dependencies
- LAN969x declarations in `lan969x.h`.
- Common Sparx5 structs and register accessors from the shared driver.
- Generated LAN969x register arrays, VCAP metadata, VCAP instance config, calendar, RGMII, and FDMA files.
- Kernel IRQ, skb queue, spinlock, and PTP timestamp infrastructure through common headers.

## Integration Points
- Device-tree or platform match code uses `lan969x_desc` as `struct sparx5_match_data`.
- Common phylink/port setup uses the port type and mapping callbacks.
- Common PTP setup installs `lan969x_ptp_irq_handler`.
- Common FDMA startup calls the LAN969x FDMA callbacks through `lan969x_ops`.
- Common VCAP initialization uses `lan969x_consts.vcaps`, `vcap_stats`, and `vcaps_cfg`.

## Risks
- Port mapping is hard-coded and must match the register target map and hardware package; a mismatch breaks MAC/PCS access.
- PTP IRQ handling assumes a valid `sparx5->ports[txport]` and correct skb timestamp IDs; missing ports or FIFO anomalies can drop timestamps.
- `lan969x_get_sdlb_group()` and `lan969x_get_hsch_max_group_rate()` do not bounds-check indices.
- QSGMII mux handling only explicitly processes `PHY_INTERFACE_MODE_QSGMII`; other modes rely on defaults.

## Test/Build Signals
- Build signal requires `CONFIG_LAN969X_SWITCH=y`.
- Runtime probe should confirm target mapping, port count, VCAP metadata, FDMA ops, and RGMII callbacks are accepted by common Sparx5 init.
- Functional signals include port bring-up across 2.5G/5G/10G/RGMII ports, QSGMII mux configuration, PTP two-step TX timestamp delivery, and scheduler shaping sanity.
