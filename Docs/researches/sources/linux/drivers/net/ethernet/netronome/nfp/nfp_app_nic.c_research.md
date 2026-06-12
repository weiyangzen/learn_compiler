# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_app_nic.c

## Purpose
This file provides shared NIC-app vNIC allocation helpers for physical-port initialization and MAC address assignment.

## Important APIs and Data Structures
- `nfp_app_nic_vnic_init_phy_port()` allocates and initializes an `NFP_PORT_PHYS_PORT` for a vNIC when an ETH table is available.
- `nfp_app_nic_vnic_alloc()` calls physical-port setup and then applies a MAC address to the netdev.
- It manipulates `struct nfp_pf`, `struct nfp_app`, `struct nfp_net`, and `struct nfp_port`.

## Control Flow
If no ETH table exists, physical-port setup is skipped. Otherwise a port is allocated, initialized from firmware/NSP ETH table data, and freed on error. A return value of `1` from physical-port init means the port is invalid but not a fatal error for allocation. The wrapper treats positive return as success without MAC setup and negative return as failure.

## Dependencies
It depends on NFP CPP/NSP headers, app/PF/net/port declarations, and port helpers such as `nfp_port_alloc()`, `nfp_port_init_phy_port()`, `nfp_port_free()`, and `nfp_net_get_mac_addr()`.

## Integration Points
`nfp_app.h` declares these helpers for app callback tables. The default NIC app and app variants can reuse them during vNIC allocation in the PF probe path.

## Risks
The positive invalid-port return convention is subtle and must be preserved by callers. MAC address assignment only happens when a valid physical port exists. ETH table absence changes behavior from physical-port-backed netdev to plain vNIC.

## Test and Build Signals
Runtime signals include successful probe with and without an ETH table, invalid-port handling, correct `phys_port_name`/devlink-port behavior for initialized ports, and expected MAC assignment.
