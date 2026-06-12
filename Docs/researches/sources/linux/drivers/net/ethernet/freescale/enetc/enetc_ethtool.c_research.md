# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_ethtool.c

## Purpose
This file implements the ENETC ethtool surface for PFs, VFs, ENETC4 PFs, and ENETC4 pseudo-PMAC devices. It exposes register dumps, string/stat counters, RSS configuration, RX flow classification, ring/coalescing settings, timestamp info, WOL, pause/link settings, RMON/MAC stats, and MAC Merge frame preemption control.

## Important APIs and Data Structures
- `enetc_pf_ethtool_ops`, `enetc_vf_ethtool_ops`, `enetc4_pf_ethtool_ops`, and `enetc4_ppm_ethtool_ops` are the main exported operation tables.
- `enetc_set_ethtool_ops()` installs the driver-data-selected ops table into a netdevice.
- Stats use static register/name tables for SI, TX/RX rings, legacy port/MAC, ENETC4 port/MAC, pMAC/eMAC, and RMON ranges.
- RX classification uses `struct ethtool_rx_flow_spec`, `struct enetc_cmd_rfse`, and `priv->cls_rules`.
- RSS functions use `si->ops->get_rss_table()` / `set_rss_table()` and direct RSS key registers.
- MAC Merge functions operate on `ENETC_MMCSR`, `ENETC_PFPMR`, `ENETC_PTCFPR()`, and `priv->mm_lock`.

## Control Flow
Register dumps calculate the length from SI ring counts and PF/QBU availability, then emit address/value pairs. Statistics functions first collect SI and ring counters, then append PF-only port/MAC counters based on revision, pseudo-MAC status, and QBU capability.

RX flow classification validates location and ring-cookie bounds, translates selected IPv4/TCP/UDP/SCTP/IP/ethernet flow specs into `enetc_cmd_rfse`, programs hardware through `enetc_set_fs_entry()`, and mirrors rule state in `priv->cls_rules`.

RSS get/set validates Toeplitz hash function, exposes the RSS key for PFs only, and delegates indirection-table access through SI ops. Coalescing converts between usecs and hardware cycles, updates interrupt-vector state, and restarts the device if running and mode changes require reconfiguration.

Timestamp info resolves a PHC either from device tree `ptp-timer` or known PCI devfn by ENETC revision. MAC Merge get/set reads and writes verification, pMAC, merge enable, fragment size, and preemptible-TC registers under `mm_lock`.

## Dependencies
- Depends on ENETC core private state (`struct enetc_ndev_priv`, rings, class rules, offload flags, interrupt vectors).
- Uses hardware definitions and accessors from `enetc_hw.h`.
- Uses phylink ethtool helpers for pause and link ksettings.
- Uses PTP clock lookup APIs and device-tree phandles.
- Uses command ring helpers from `enetc_cbdr.c` for RX flow steering.

## Integration Points
- PF/VF setup calls `enetc_set_ethtool_ops()` through common or VF netdev setup.
- PF and VF netdevice operations rely on RX flow rules programmed here.
- QBU/MAC Merge state is consumed by PF link code through `enetc_mm_link_state_update()` and `enetc_mm_commit_preemptible_tcs()`.
- RSS key initialization from PF code calls exported `enetc_set_rss_key()`.

## Risks
- Register and stats tables must stay aligned with `get_sset_count()` and `get_strings()` ordering; mismatches break ethtool stats output.
- RX flow steering supports only a subset of flow types and ignores some masks/ToS fields; users may expect broader ethtool support.
- Coalescing restart calls stop/start while the interface is running, so error handling and race behavior depend on core ENETC lifecycle code.
- MAC Merge relies on polling for verification success and documented hardware workarounds; timeouts leave preemptible TCs disabled.
- PHC lookup by hard-coded PCI devfn is revision-specific and sensitive to platform topology.

## Test and Build Signals
- Build should cover all four ethtool ops tables and QBU-disabled/QBU-enabled cases.
- Runtime tests should exercise `ethtool -S`, register dump, RSS key/indir get/set, RX NFC add/delete/list, coalescing changes while up/down, timestamp info with and without PTP, WOL via PHY, link ksettings, pause settings, and MAC Merge enable/disable.
- Regression checks should verify stat counts exactly match returned strings and values for PF, VF, ENETC4 PF, pseudo-MAC, and pMAC-capable devices.
