# Research: sources/linux/drivers/staging/octeon/ethernet-rgmii.c

## Purpose
Adds RGMII/GMII-specific link polling and 10 Mbps preamble-error handling for Octeon Ethernet ports.

## Important APIs/Data Structures
Uses `global_register_lock`, `struct octeon_ethernet`, `union cvmx_helper_link_info`, `union cvmx_gmxx_rxx_frm_ctl`, and `union cvmx_ipd_sub_port_fcs`. Public entry point is `cvm_oct_rgmii_open()`.

## Control Flow
Opening delegates to `cvm_oct_common_open()` with `cvm_oct_rgmii_poll()`. The poller reads helper link state, programs hardware link state if it changed, runs preamble-error checks, updates netif carrier, and logs transitions. Preamble checks enable normal preamble/FCS handling on speed changes, but if 10 Mbps receives PCTERR, hardware preamble checking is disabled and software RX cleanup handles malformed preambles.

## Dependencies
Depends on common MDIO/link helpers, Octeon GMX/IPD CSRs, netdev carrier APIs, and periodic polling scheduled by the core.

## Integration Points
Selected by `ethernet.c` for GMII/RGMII interface modes. RX error handling in `ethernet-rx.c` relies on this file disabling hardware preamble checking before attempting software repair.

## Risks
Global CSR changes affect more than one port and require locking. The 10 Mbps workaround changes FCS stripping/preamble behavior and must stay aligned with RX error parsing. Polling is required even with PHYLIB on true RGMII ports.

## Test/Build Signals
RGMII ports should open, report carrier changes, handle 10 Mbps peers with preamble anomalies, and avoid persistent PCTERR drops after the workaround activates.
