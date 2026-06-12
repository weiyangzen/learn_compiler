# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_vcap_debugfs.c

## Purpose

`lan966x_vcap_debugfs.c` provides LAN966x-specific debug output for VCAP port configuration. It prints whether IS1, IS2, or ES0 is enabled on a port and decodes the per-lookup key-selection mode programmed in hardware.

## Important APIs/Data Structures

- `lan966x_vcap_port_info()` is the exported debug callback. It receives a `struct net_device`, `struct vcap_admin`, and `struct vcap_output_print`.
- `lan966x_vcap_is1_port_keys()` prints IS1 enable state and lookup key-selection modes for other, IPv4, IPv6, and real-time categories.
- `lan966x_vcap_is2_port_keys()` prints IS2 enable state and per-lookup parser selections for SNAP, OAM, ARP, IPv4 other, IPv4 TCP/UDP, and IPv6.
- `lan966x_vcap_es0_port_keys()` prints ES0 enable state from the REW port configuration.
- Output is emitted through `out->prf(out->dst, ...)`, keeping formatting controlled by the generic VCAP debugfs layer.

## Control Flow

`lan966x_vcap_port_info()` extracts the LAN966x port from the netdev, finds the `vcap_info` name for `admin->vtype`, prints the VCAP name, and dispatches by VCAP type. Unknown VCAP types print `no info`.

IS1 output reads `ANA_VCAP_CFG(port)` to report global S1 enablement, then loops over `admin->lookups`. For each lookup it reads `ANA_VCAP_S1_CFG(port, lookup)` and decodes hardware key selectors into strings such as normal, 7tuple, double-VLAN, DMAC/VID, IPv4 5tuple, IPv6 normal, and follow-other.

IS2 output reads `ANA_VCAP_S2_CFG(port)` once and loops over lookups, interpreting disable bits as parser/keyset choices. It also decodes the IPv6 selector into IPv6 TCP/UDP/other, IPv6 standard, IPv4 fallback, or MAC EtherType mode.

ES0 output reads `REW_PORT_CFG(port)` and prints whether ES0 is enabled.

## Dependencies

- `lan966x_main.h` for port structures and register access helpers.
- `lan966x_vcap_ag_api.h` and generic VCAP headers for admin/info/output structures and generated names.
- Generated register macros for ANA VCAP configuration and REW port configuration.
- Netdevice naming via `netdev_name()`.

## Integration Points

- The generic VCAP debugfs infrastructure calls `lan966x_vcap_port_info()` for LAN966x ports.
- TC flower and PTP VCAP rules depend on the port key-selection modes printed here; mismatched keysets explain rule validation or hit failures.
- VCAP initialization provides `admin->lookups`, which controls how many lookup configurations are printed.

## Risks

- The decode tables must track hardware encoding constants. Incorrect strings can mislead debugging even when hardware is programmed correctly.
- IS2 bit extraction uses lookup-dependent masks; if hardware encodes multi-bit fields differently, output may report the wrong parser mode.
- Debugfs reads live registers without locking in this file, so output can race with concurrent VCAP reconfiguration and show transient mixed state.
- This file is observational only; it does not validate or repair keyset configuration.

## Test/Build Signals

- Build signal: generated selector constants and VCAP output structures must be available.
- Runtime signal: reading VCAP debugfs for a LAN966x port should print sections named `is1`, `is2`, or `es0` with the port number and netdev name.
- Configuration tests should change IS1/IS2/ES0 port key modes and verify debug output changes accordingly.
- TC diagnostics should correlate failed or successful flower rules with the printed keyset modes.
