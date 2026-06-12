# Research: sources/linux/drivers/net/phy/microchip_rds_ptp.h

## Purpose

This header defines the register map, constants, state structures, and external interface for the Microchip RDS PTP support used by LAN887x-class PHY code. It separates the optional PTP implementation from the PHY driver by providing real prototypes when `CONFIG_MICROCHIP_PHY_RDS_PTP` is enabled and inert inline stubs otherwise.

## Important APIs/Data Structures

- `struct mchp_rds_ptp_clock` embeds `struct mii_timestamper`, owns the `struct ptp_clock`, transmit and receive skb queues, pending RX timestamp list, `ptp_clock_info` capabilities, timestamp filter state, base addresses, MMD number, pin configuration, and locks.
- `struct mchp_rds_ptp_rx_ts` stores an ingress timestamp plus the PTP sequence id used for skb matching.
- `enum mchp_rds_ptp_base` selects clock-register versus port-register base addressing.
- `enum mchp_rds_ptp_fifo_dir` identifies ingress or egress timestamp FIFO flushing.
- Public entry points are `mchp_rds_ptp_probe()`, `mchp_rds_ptp_top_config_intr()`, and `mchp_rds_ptp_handle_interrupt()`.

## Control Flow

The header's control role is compile-time dispatch. With RDS PTP enabled, callers link against the C implementation. Without it, `mchp_rds_ptp_probe()` returns `NULL`, interrupt configuration reports success, and interrupt handling returns `IRQ_NONE`, allowing the LAN887x driver to build without PTP support.

## Dependencies

It depends on kernel PTP clock APIs, PTP packet classification, hardware timestamping configuration types, MII and PHY core definitions, sk_buffs, locking primitives through included headers, and common bit macros such as `BIT()` and `GENMASK()`.

## Integration Points

The base-address macros `BASE_CLK()`, `BASE_PORT()`, and `PTP_MMD()` are consumed by the implementation's MMD accessors. LAN887x setup in `microchip_t1.c` passes the MMD and base addresses to `mchp_rds_ptp_probe()`, then routes top-level P1588 interrupts through the exported interrupt helpers.

## Risks

The register map is dense and split between clock, port, interrupt, classifier, FIFO, and periodic-output blocks, so incorrect base selection can silently program the wrong hardware region. The stub path returns `NULL`, not an error pointer, so callers must handle both no-support and error-pointer cases correctly. The timestamp matching structures rely on PTP sequence ids, which can collide if queues are stale or not flushed.

## Test/Build Signals

Build signals are successful compilation with both `CONFIG_MICROCHIP_PHY_RDS_PTP=y/m` and disabled. Runtime signals include a registered PHC, `phydev->mii_ts` assignment, working `ethtool -T` hardware timestamp capabilities, and LAN887x interrupts being handled by the RDS PTP path when timestamping is enabled.
