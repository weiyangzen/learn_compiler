# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_port.c

## Purpose
Implements common NFP port helpers used by physical netdevs and representors. It resolves ports from netdevs, exposes parent IDs and physical port names, delegates TC setup, guards feature changes with active offloads, refreshes physical ETH table state, configures physical port up/down state, and allocates/frees `struct nfp_port`.

## Important APIs/Data Structures
- `nfp_port_from_netdev()` maps NFP data netdevs and representors to their `nfp_port`.
- `nfp_port_get_port_parent_id()` reports the device serial as the physical parent ID.
- `nfp_port_setup_tc()` delegates TC setup to the app.
- `nfp_port_set_features()` rejects disabling HW TC while offloads are active.
- `__nfp_port_get_eth_port()` and `nfp_port_get_eth_port()` return physical ETH table data, refreshing if needed.
- `nfp_port_get_phys_port_name()` formats `pN`, `pNsM`, `pfN`, `pfNsM`, or `pfNvfM`.
- `nfp_port_configure()`, `nfp_port_init_phy_port()`, `nfp_port_alloc()`, and `nfp_port_free()` handle port lifecycle/configuration.

## Control Flow
Most operations first resolve the port from a netdev and reject unknown types. Physical ETH port lookup optionally refreshes stale state if `NFP_PORT_CHANGED` is set. `nfp_port_configure()` only calls NSP configuration for physical ports and skips forced ports. Physical port init validates the ETH table entry and marks the port invalid when firmware reports configuration override changes.

## Dependencies
Uses NFP netdev/representor type checks, app TC hooks, CPP serial access, NSP ETH table/configuration helpers, and port-refresh functions declared in `nfp_port.h`.

## Integration Points
Representor and PF netdev ops use these helpers for TC, port naming, parent IDs, and feature validation. PF probe initializes physical port state through `nfp_port_init_phy_port()`. Port refresh in `nfp_net_main.c` updates the ETH table data used here.

## Risks
Unknown netdev types trigger a warning and return no port. Disabling HW TC with active offloads is rejected to avoid orphaning hardware rules. Physical port state can become invalid after firmware config changes and requires driver reload or representor cleanup.

## Test/Build Signals
Build signals include netdev type helpers and app hooks resolving. Runtime signals include correct `phys_port_name` output, stable parent IDs, TC setup delegation, feature-change refusal while offloads are active, and physical port configure calls succeeding or cleanly ignoring unsupported firmware operations.
