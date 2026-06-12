# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_port.h

## Purpose
Declares Sparx5 port helpers, port mapping inlines, status structures, and per-port QoS data structures used by netdev, phylink, TC, and hardware configuration code.

## Important APIs/Data Structures
The header defines rewrite mode constants, inline classifiers for 2.5G/5G/10G/25G/RGMII ports, target-device mapping helpers, `struct sparx5_port_status`, and QoS map structures for PCP, DEI, DSCP, and rewrite behavior. It declares `sparx5_port_init()`, `sparx5_port_config()`, `sparx5_port_pcs_set()`, `sparx5_serdes_set()`, `sparx5_get_port_status()`, `sparx5_port_enable()`, and QoS setter APIs.

## Control Flow
This file has no independent runtime flow beyond inline mapping helpers. Callers use its helpers to determine target register blocks, PCS blocks, and scheduler/device indexes before programming hardware in `sparx5_port.c`.

## Dependencies
Includes `sparx5_main.h` and relies on `struct sparx5`, `struct sparx5_port`, `struct sparx5_port_config`, `struct sparx5_ops`, `SPX5_PRIOS`, and target constants.

## Integration Points
Used by `sparx5_netdev.c`, `sparx5_phylink.c`, and `sparx5_port.c`. Its QoS structures are consumed by DCB/QoS configuration paths outside this subset and implemented in `sparx5_port.c`.

## Risks
Port-number based inline classification must match the chip variant; this header hardcodes Sparx5 ranges and delegates runtime variant-specific indexing to `ops->get_port_dev_index()`. QoS array sizes are contract-sensitive because callers fill maps that hardware loops consume directly.

## Test/Build Signals
Build failures expose stale prototypes or missing struct definitions. Runtime validation comes indirectly through correct register target selection for each physical port, successful speed configuration, and QoS map programming across all priorities and DSCP values.
