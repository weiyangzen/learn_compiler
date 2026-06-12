# Research: sources/linux/drivers/net/ethernet/sfc/ef100_nic.h

## Purpose
`ef100_nic.h` declares EF100 NIC-type objects, EF100 lifecycle helpers, stats identifiers, private NIC state, capability helpers, and MCDI-facing utility APIs used by PCI, netdev, and representor code.

## Important APIs and Data Structures
- `extern const struct efx_nic_type ef100_pf_nic_type` and `ef100_vf_nic_type` are selected by PCI device IDs in `ef100.c`.
- `enum EF100_STAT_*` extends generic software stats with EF100 MAC statistic indices.
- `struct ef100_nic_data` stores EF100 private runtime state: MCDI buffer, datapath capability words, PF index, warm boot count, port ID, event queue phases, stats array, MAE m-port/interface state, MAE privilege flag, and TSO design limits.
- `efx_ef100_has_cap(caps, flag)` tests capability bits using MCDI capability bit names.
- Declared helpers include `ef100_probe_netdev_pf()`, `ef100_probe_vf()`, `ef100_remove()`, `efx_ef100_init_datapath_caps()`, `ef100_phy_probe()`, `ef100_filter_table_probe()`, `ef100_get_mac_address()`, and `efx_ef100_lookup_client_id()`.

## Control Flow
This header does not execute code directly, but it defines the state shared through EF100 control flow. PCI probe selects a NIC type; NIC probe allocates and fills `struct ef100_nic_data`; netdev probe consumes TSO and capability fields; event processing updates `evq_phases`; statistics update reads and writes `stats`; representor and MAE setup consume m-port fields and privilege booleans.

## Dependencies
It includes `net_driver.h` and `nic_common.h`, so it depends on the common SFC definitions for `struct efx_nic`, `struct efx_nic_type`, `struct efx_buffer`, and generic stat numbering. It also depends on kernel Ethernet constants and MCDI capability naming through included common headers.

## Integration Points
`ef100.c` consumes the NIC type declarations. `ef100_netdev.c` uses lifecycle, capability, PHY, filter, and MAC helpers plus `struct ef100_nic_data`. `ef100_nic.c` defines every declared helper and both NIC types. `ef100_rep.c` reads `struct ef100_nic_data` for PF index, port ID, MAE privilege, and local interface/m-port information.

## Risks
- `struct ef100_nic_data` is shared widely; adding fields or changing semantics can affect PCI probe, netdev setup, stats, TC/MAE, and representors.
- Capability tests are macro-based and tied to MCDI field names; using the wrong capability word with `efx_ef100_has_cap()` can silently test the wrong bit namespace.
- The stats enum starts at `GENERIC_STAT_COUNT`; changes to generic stats affect EF100 stat indexing and the fixed-size `stats` array.

## Test and Build Signals
Build signals include all EF100 implementation files agreeing on `struct ef100_nic_data` layout and exported helper signatures. Runtime signals include correct capability gating, stable ethtool stat names/counts, proper PF/VF NIC-type selection, and valid MAE/representor behavior from the m-port fields.
