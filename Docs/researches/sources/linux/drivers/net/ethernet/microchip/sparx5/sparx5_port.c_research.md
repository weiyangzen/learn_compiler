# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_port.c

## Purpose
Implements low-level Sparx5 port hardware setup: link status decoding, speed/interface validation, SerDes/PCS/MAC configuration, queue flushing during reconfiguration, flow control, VLAN tag awareness, forwarding enable, and per-port QoS classification/rewrite programming.

## Important APIs/Data Structures
Public APIs include `sparx5_get_port_status()`, `sparx5_port_mux_set()`, `sparx5_port_fwd_urg()`, `sparx5_serdes_set()`, `sparx5_port_pcs_set()`, `sparx5_port_config()`, `sparx5_port_init()`, `sparx5_port_enable()`, QoS setters, and `sparx5_get_internal_port()`. The central data structure is `struct sparx5_port_config`, with status reported through `struct sparx5_port_status`.

## Control Flow
Status reads route to DEV2G5 PCS status for SGMII/QSGMII/1G/2.5G modes or high-speed SFI status for Base-R. PCS changes first detect low/high device transitions, switch device muxing, disable and flush the old/current device, then enable the correct PCS path. MAC config validates speed/interface, configures RGMII if needed, sets low-speed MAC registers when applicable, configures pause behavior, watermarks, forward urgency, and enables the QFWD port. Initialization programs pause thresholds, ATOP, BPDU filtering, VLAN tag awareness, signal detect, default IFGs, high-speed max length and PTP stamper settings.

## Dependencies
Depends on `sparx5_main_regs.h`, `sparx5_main.h`, `sparx5_port.h`, PHY/SerDes APIs, DCB definitions, `struct sparx5_ops`, and many generated register macros.

## Integration Points
Phylink calls PCS and MAC config functions. Netdev open/stop toggles `sparx5_port_enable()` and SerDes power. QoS functions are configured by DCB/QoS paths. Packet injection uses `sparx5_get_internal_port()` for CPU ports.

## Risks
Reconfiguration is hardware-sequencing sensitive: disabling RX, queue forwarding, dequeueing, flow control, flushing, reset, and PCS disable must remain ordered. Unsupported speed/interface combinations return `-EINVAL`. Global DSCP and rewrite maps are programmed from per-port calls, so changes can affect all ports.

## Test/Build Signals
Signals include phylink link-up across SGMII/QSGMII/Base-X/Base-R, queue flush timeout logs, correct pause behavior, VLAN tag parsing, QoS PCP/DSCP classification tests, and no traffic loss after speed changes. Build signals are register macro and PHY API compatibility.
