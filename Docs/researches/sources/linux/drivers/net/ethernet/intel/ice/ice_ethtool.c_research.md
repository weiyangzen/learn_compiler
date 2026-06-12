# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_ethtool.c

## Purpose

`ice_ethtool.c` is the primary ethtool integration layer for the Intel ICE Ethernet driver. It exposes device information, diagnostics, statistics, link settings, FEC and pause controls, RSS configuration, ring/channel sizing, interrupt coalescing, Wake-on-LAN, module EEPROM access, timestamping data, reset handling, and representor-safe ethtool operations through `struct ethtool_ops`.

The file is a translation layer between generic Linux ethtool requests and ICE driver internals. It reads and writes PF/VSI state, calls Admin Queue helpers for firmware-visible settings, and delegates Flow Director ntuple rules to `ice_ethtool_fdir.c`.

## Important APIs and Data Structures

- `struct ice_stats` describes ethtool statistic names, field sizes, and offsets into `struct ice_vsi` or `struct ice_pf`.
- `ice_gstrings_vsi_stats`, `ice_gstrings_pf_stats`, and `ice_gstrings_test` define exported statistic and self-test string tables.
- `struct ice_priv_flag` and `ice_gstrings_priv_flags` map ethtool private flags to `pf->flags` bits such as `ICE_FLAG_FW_LLDP_AGENT` and `ICE_FLAG_VF_VLAN_PRUNING`.
- `ice_adv_lnk_speed_maps` maps ethtool link-mode bitsets to ICE Admin Queue speed masks and is initialized by `ice_adv_lnk_speed_maps_init()`.
- `ice_ethtool_ops` is the main exported operations table installed by `ice_set_ethtool_ops()`.
- `ice_ethtool_safe_mode_ops` limits the operation set when package load or safe mode restricts advanced features.
- `ice_ethtool_repr_ops` exposes a narrow operation set for VF port representors.
- Link configuration is centered around `struct ethtool_link_ksettings`, `struct ice_port_info`, `struct ice_aqc_get_phy_caps_data`, and `struct ice_aqc_set_phy_cfg_data`.
- RSS configuration uses `struct ethtool_rxfh_param`, `struct ethtool_rxfh_fields`, `struct ice_rss_hash_cfg`, VSI RSS key/LUT storage, and ICE flow hash field constants.

## Control Flow

Driver setup calls one of `ice_set_ethtool_ops()`, `ice_set_ethtool_safe_mode_ops()`, or `ice_set_ethtool_repr_ops()` to attach the right `ethtool_ops` table to a netdev.

Information queries are mostly direct adapters:

- `ice_get_drvinfo()` formats driver, firmware, NVM, OROM, and PCI bus information.
- `ice_get_regs()` dumps a fixed register list and appends extended SerDes equalization data through `ice_get_extended_regs()`.
- `ice_get_strings()`, `ice_get_sset_count()`, and `ice_get_ethtool_stats()` must stay in lockstep so userspace receives stable name/value arrays.
- module EEPROM queries identify SFP/QSFP layout in `ice_get_module_info()` and then read SFF EEPROM blocks in `ice_get_module_eeprom()`.

Self-test flow is handled by `ice_self_test()`. Offline mode sets `ICE_TESTING`, refuses to run with active VFs, stops the netdev if needed, runs link, EEPROM, interrupt, loopback, and register tests, then reopens the netdev. Online mode only runs the link test and reports other tests as skipped/pass.

Link setup follows a read-validate-program sequence. `ice_get_link_ksettings()` builds supported and advertised ethtool modes from PHY type tables and media capabilities. `ice_set_link_ksettings()` validates requested advertising bits against supported modes, serializes with `ICE_CFG_BUSY`, builds a PHY config, handles autoneg via `ice_setup_autoneg()`, converts requested ethtool speeds to ICE PHY types, drops carrier if needed, and applies `ice_aq_set_phy_cfg()`.

Queue and RSS flows are similarly guarded:

- `ice_set_ringparam()` validates descriptor counts, blocks changes with AF_XDP attached, allocates replacement ring resources, brings the VSI down, swaps rings, and brings it back up.
- `ice_set_channels()` rejects unsafe combinations such as active ADQ, active Flow Director filters, too few queues for traffic classes, and active RDMA before reconfiguring queues.
- `ice_get_rxfh()` reads RSS key/LUT and adjusts ADQ queue offsets.
- `ice_set_rxfh()` rejects unsupported hash functions and ADQ, updates symmetric Toeplitz mode, saves user RSS key/LUT, and programs hardware.
- `ice_set_rxfh_fields()` maps ethtool flow hash fields to ICE flow header/hash fields and calls `ice_add_rss_cfg()`.

Flow Director ethtool commands enter through `ice_set_rxnfc()` and `ice_get_rxnfc()`, then dispatch to `ice_add_fdir_ethtool()`, `ice_del_fdir_ethtool()`, `ice_get_ethtool_fdir_entry()`, or `ice_get_fdir_fltr_ids()`.

## Dependencies

This file includes `ice.h`, `ice_ethtool.h`, `ice_flow.h`, `ice_fltr.h`, and `ice_lib.h`, plus DCB and net headers. It depends on many ICE subsystem helpers:

- Admin Queue and PHY helpers such as `ice_aq_get_phy_caps()`, `ice_aq_set_phy_cfg()`, `ice_aq_get_port_options()`, `ice_aq_get_phy_equalization()`, `ice_aq_sff_eeprom()`, `ice_aq_set_mac_loopback()`, and `ice_aq_get_fec_stats()`.
- VSI/ring lifecycle helpers such as `ice_down()`, `ice_up()`, `ice_vsi_recfg_qs()`, `ice_setup_tx_ring()`, `ice_setup_rx_ring()`, `ice_lb_vsi_setup()`, and `ice_vsi_release()`.
- Statistics helpers such as `ice_update_pf_stats()`, `ice_update_vsi_stats()`, `ice_fetch_tx_ring_stats()`, and `ice_fetch_rx_ring_stats()`.
- RSS/flow helpers such as `ice_get_rss()`, `ice_set_rss_lut()`, `ice_set_rss_key()`, `ice_set_rss_hfunc()`, `ice_add_rss_cfg()`, and `ice_get_rss_cfg()`.
- Flow Director helpers defined in the paired FDir files.

It also relies on kernel ethtool, netdevice, PCI, DMA, RCU, bitmap, PTP timestamping, DCB, XDP, and SFF module APIs.

## Integration Points

- Public installation functions at the bottom of the file connect this module to netdev registration.
- The ethtool ntuple path integrates with `ice_ethtool_fdir.c` for Flow Director filter CRUD.
- Link/FEC/pause operations integrate with firmware through PHY Admin Queue commands and with DCB/PFC state via `pi->qos_cfg`.
- Ring and channel changes integrate with VSI queue resource allocation, XDP resources, ADQ state, RDMA auxiliary device locking, RSS LUT sizing, and traffic class constraints.
- Stats reporting integrates PF, VSI, queue, PFC priority, MAC, pause, RMON, FEC, and timestamping counters into ethtool-visible surfaces.
- Representor operations reuse the shared driver-info/stat helpers but bind them to `repr->src_vsi`.

## Risks

- Ettool statistics require stable string count, order, and value order. Changing one side without the other can corrupt userspace interpretation.
- Link mode conversion relies on PHY type lookup tables in `ice_ethtool.h`; missing or incorrect mappings can advertise unsupported speeds or hide valid modes.
- Several configuration paths serialize on state bits such as `ICE_CFG_BUSY`, `ICE_TESTING`, and `ICE_VSI_DOWN`; missing cleanup can leave configuration blocked.
- Ring resizing allocates replacement resources before swapping them into live VSI state. Error unwind paths must preserve old rings and free temporary rings correctly.
- Flow-control changes must respect PFC/DCB state; allowing link flow control while PFC is enabled would create conflicting behavior.
- RSS changes are blocked with ADQ active. Bypassing that guard could misroute queues because ADQ adjusts LUT interpretation.
- Module EEPROM reads rely on SFP/QSFP address/page rules; bad offset/page logic can return misleading module data.
- Loopback self-test directly programs MAC loopback, temporary filters, rings, and DMA descriptors, so cleanup order is important after partial failures.

## Test and Build Signals

- Build coverage should include the ICE driver with ethtool, DCB, PTP, XDP, and representor-related configurations enabled enough to compile all referenced branches.
- Runtime signals include `ethtool -i`, `ethtool -S`, `ethtool -k/-K`-adjacent link operations, `ethtool -g/-G`, `ethtool -l/-L`, `ethtool -c/-C`, `ethtool -x/-X`, `ethtool -n/-N`, `ethtool --show-fec/--set-fec`, `ethtool -m`, and `ethtool --reset`.
- Offline diagnostics via `ethtool -t <dev> offline` exercise register, EEPROM, interrupt, loopback, and link test paths, but require no active VFs.
- Useful negative tests include safe mode, active ADQ, active Flow Director filters while changing channels, AF_XDP attached while resizing rings, active RDMA while changing channels, and PFC enabled while setting link pause.
- Static analysis should pay special attention to array sizes, ethtool string counts, DMA map/unmap paths, lock/state-bit cleanup, and error unwinds in ring/channel changes.
