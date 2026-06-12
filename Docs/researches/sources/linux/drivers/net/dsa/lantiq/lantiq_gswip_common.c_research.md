# Research: sources/linux/drivers/net/dsa/lantiq/lantiq_gswip_common.c

## Purpose
This file implements the shared DSA behavior for Lantiq/Intel/MaxLinear GSWIP switch cores. It translates DSA's bridge/VLAN/FDB model into GSWIP PCE tables, manages switch setup and MDIO access, handles phylink state programming, exposes statistics and EEE support, and registers the DSA switch for hardware front ends.

## Important APIs/Data Structures
- `struct gswip_pce_table_entry` is the serialized representation of PCE table keys, values, mask, table ID, validity, and lookup mode.
- `gswip_rmon_cnt[]` maps ethtool statistic names to buffer-manager RAM counter offsets and widths.
- `gswip_pce_table_entry_read()` and `gswip_pce_table_entry_write()` serialize access to indirect PCE tables under `pce_table_lock`.
- `gswip_switch_ops` implements the DSA callbacks for setup, teardown, port setup, bridge flags, bridge join/leave, VLANs, STP, FDB, stats, MTU, EEE, HSR, and phylink capabilities.
- `gswip_phylink_mac_ops` programs MII mode, link, speed, duplex, pause, LPI, and optional PCS selection.
- `gswip_probe_common()` is exported for front-end probes.

## Control Flow
`gswip_probe_common()` initializes the PCE lock, allocates and fills `dsa_switch`, computes normalized hardware version, registers the DSA switch, and validates a single supported CPU port. During DSA setup, the switch is reset, all ports are disabled and put into VLAN-unaware mode, the MDIO block is enabled, PCE microcode is loaded, unknown traffic maps are directed to CPU ports, PHY autopolling is disabled, an MDIO bus is registered, CPU special-tag handling is enabled, VLAN-aware switching is enabled, and the MAC table is flushed. Runtime DSA callbacks then update PCE VLAN/FDB tables, port state, DMA enables, and MAC/MII link registers.

## Dependencies
The common code depends on DSA, phylink, phylib, OF MDIO helpers, VLAN and bridge helpers, regmap polling, and shared register definitions from `lantiq_gswip.h`. It expects `gswip_priv` to contain valid `gswip`, `mdio`, and `mii` regmaps plus a complete `gswip_hw_info`.

## Integration Points
`lantiq_gswip.c` and `mxl-gsw1xx.c` both call `gswip_probe_common()`. Hardware descriptors provide PCE microcode, tag protocol, port capability callbacks, optional PCS selection, and optional port setup. DSA bridge and VLAN operations are mapped to Active VLAN, VLAN Mapping, and MAC Bridge PCE tables, with CPU ports included for exception and software handling.

## Risks
The hardware bridge model differs from DSA, so VLAN/FID bookkeeping must remain coherent across bridge joins, leaves, VLAN add/delete, and PVID changes. PCE and buffer-manager indirect accesses need polling and locking. VLAN table capacity is limited to 64 software slots. Fast aging and FDB dump scan 2048 MAC bridge entries, so error handling and latency matter. The source contains duplicated statements in a few places, which are build and review signals. MTU is capped due to documented lock-up/drop behavior above practical packet sizes.

## Test/Build Signals
Build both hardware front ends against this common object. Runtime signals include successful PCE microcode load, MDIO bus registration, CPU-port validation errors for bad device trees, bridge/VLAN traffic isolation, FDB add/delete/dump, STP transitions, ethtool counter reads, EEE toggling on supported versions, and correct tag protocol traffic for each front end.
