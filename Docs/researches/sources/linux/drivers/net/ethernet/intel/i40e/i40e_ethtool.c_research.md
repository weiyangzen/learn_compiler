# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_ethtool.c

## Purpose

`i40e_ethtool.c` implements the i40e driver's ethtool interface. It exposes driver/device information, register and EEPROM access, link settings, FEC, pause parameters, ring sizing, statistics, diagnostics, WoL, LED identification, interrupt coalescing, RSS, Flow Director rules, channels, private flags, module EEPROM, timestamping, EEE, and recovery-mode ethtool operations.

## Important APIs/Data Structures

- `struct i40e_stats` describes one exported statistic by string, field size, and offset from a base structure.
- `I40E_STAT` and related macros build static stat descriptors for netdev, VSI, PF, VEB, PFC, and queue stats.
- `struct i40e_priv_flags` maps ethtool private flag strings to PF flag bits and read-only status.
- `i40e_ethtool_ops` is the main ethtool operation table; `i40e_ethtool_recovery_mode_ops` is a restricted table for recovery mode.
- Link APIs: `i40e_get_link_ksettings()`, `i40e_set_link_ksettings()`, `i40e_nway_reset()`.
- FEC APIs: `i40e_get_fec_param()`, `i40e_set_fec_param()`, and internal `i40e_set_fec_cfg()`.
- Stats/string APIs: `i40e_get_sset_count()`, `i40e_get_strings()`, `i40e_get_ethtool_stats()`.
- Ring/channel/coalesce APIs: `i40e_get_ringparam()`, `i40e_set_ringparam()`, `i40e_get_channels()`, `i40e_set_channels()`, and per-queue coalescing helpers.
- RSS APIs: `i40e_get_rxfh()`, `i40e_set_rxfh()`, `i40e_get_rxfh_fields()`, `i40e_set_rxfh_fields()`.
- Flow Director APIs: `i40e_get_rxnfc()`, `i40e_set_rxnfc()`, `i40e_add_fdir_ethtool()`, `i40e_del_fdir_entry()`, and input-set/flexible-PIT helpers.
- Module/EEE APIs: `i40e_get_module_info()`, `i40e_get_module_eeprom()`, `i40e_get_eee()`, `i40e_set_eee()`.

## Control Flow

Ettool registration is simple: `i40e_set_ethtool_ops()` selects full operations unless `__I40E_RECOVERY_MODE` is set, in which case only driver info and NVM access remain.

Link-setting flow:

1. Get path builds supported/advertising masks from current link status or PHY capabilities, intersects them with NVM-supported PHY types, then sets speed, duplex, port, autoneg, and pause advertisement.
2. Set path rejects non-controlling partitions, non-main VSIs, unsupported media/backplane devices, unsupported advertised modes, and unsupported base-field changes.
3. It serializes with `__I40E_CONFIG_BUSY`, reads PHY capabilities, builds `i40e_aq_set_phy_config`, optionally drops carrier/queues, sends the Admin Queue set command, and refreshes link info.

Statistics flow:

1. Count and string functions return a stable layout for the lifetime of a netdev.
2. `i40e_get_ethtool_stats()` refreshes stats, copies netdev/VSI/queue stats, and for the controlling main VSI adds optional VEB, PF, and PFC stats.
3. Queue stats are copied under RCU and `u64_stats_fetch` retry loops.

Ring/channel/coalesce flow:

1. Ring resize validates descriptor counts, blocks AF_XDP-attached Rx rings, serializes config, allocates replacement resources, takes the interface down if running, swaps rings, and brings it back up.
2. Channel changes only support combined queues on the main VSI, reject mqprio TC mode, preserve Flow Director sideband vector state, and refuse reductions that would invalidate existing Flow Director queue targets.
3. Coalesce get/set reads or updates per-ring ITR settings and the VSI interrupt rate limit, with range checks and adaptive-coalescing constraints.

RSS and Flow Director flow:

1. RSS hash field operations map ethtool flow types to hardware PCTYPEs and update `GLQF_HASH_INSET` plus HENA bits.
2. Flow Director insertion parses user-defined flexible data, validates masks against hardware input-set limitations, may update global input-set registers, allocates a filter, rejects duplicate match criteria, links it into `pf->fdir_filter_list`, and programs hardware.
3. Flow Director deletion removes the software/hardware rule, prunes unused flexible PIT offsets, and may re-enable Flow Director.

## Dependencies

- Includes `i40e_devids.h`, `i40e_diag.h`, `i40e_txrx_common.h`, `i40e_virtchnl_pf.h`, and `<linux/net/intel/libie/pctype.h>`.
- Uses many i40e core structures: `i40e_pf`, `i40e_vsi`, `i40e_hw`, `i40e_ring`, `i40e_fdir_filter`, `i40e_flex_pit`, VEB/VF state, PTP state, and NVM update state.
- Depends on Admin Queue helpers for PHY, NVM, LLDP, switch config, LEDs, module EEPROM, and link refresh.
- Depends on Tx/Rx resource helpers for descriptor allocation, RSS configuration, queue reconfiguration, XDP/AF_XDP state, and interface up/down.
- Uses kernel ethtool, netdevice, bitmap, list/hlist, RCU, PTP, and endian APIs.

## Integration Points

- Netdev ethtool dispatch calls the functions through `i40e_ethtool_ops`.
- Link, FEC, pause, EEE, module EEPROM, WoL, and private flags integrate with firmware through Admin Queue commands and PF flags/state bits.
- Ring and channel operations integrate with queue resource allocation, RSS queue mapping, Flow Director filters, and netdev carrier/queue state.
- Statistics integrate with the driver's periodic stats model and queue/VEB/PFC counters.
- Flow Director ethtool rules share the same PF filter list and hardware programming path as sideband Flow Director support.
- Recovery mode deliberately narrows integration to NVM update access and basic driver information.

## Risks

- Many operations depend on hardware, firmware/NVM capability bits, and partition ownership. Unsupported combinations must fail cleanly to avoid changing shared port state.
- Stable ethtool stat counts are required across separate count/string/data ioctls; adding runtime-conditional stats would break userspace expectations.
- Ring resize has complex live-interface swap and error unwinding, with special XDP and AF_XDP constraints.
- Flow Director input sets are global per flow type and in MFP mode may affect other partitions; the code must reject unsafe changes when filters already exist or MFP is enabled.
- Flexible PIT programming has strict ordering, size, and offset limits. Bad ordering can disable flexible field parsing in hardware.
- NVMUpdate access via EEPROM hooks must reject reset-in-progress states and validate magic values to avoid corrupting firmware state.
- Private flag changes can trigger resets, LLDP firmware state changes, FEC changes, or Flow Director flushes; partial side effects before final bitmap copy are a review focus.

## Test/Build Signals

- Build coverage should include ethtool API signature compatibility, especially modern `kernel_ethtool_*` parameters and `ethtool_rxfh_param`.
- Runtime smoke tests: `ethtool -i`, `-S`, `-k`/private flags, `-g`/`-G`, `-c`/`-C`, `-l`/`-L`, `-x`/`-X`, `--show-fec`/`--set-fec`, `--show-eee`/`--set-eee`, and module EEPROM reads where hardware supports them.
- Link-setting tests need multiple PHY/media types, autoneg states, and partition ids.
- Flow Director tests should cover add/delete/list, duplicate rejection, VF queue targets, drop rules, IPv4/IPv6 masks, VLAN masks, flexible offsets, MFP rejection, and channel reduction with active filters.
- Fault and reset-state tests should cover `__I40E_CONFIG_BUSY`, reset recovery pending, NVMUpdate busy, allocation failure during ring resize, and recovery-mode operation selection.
