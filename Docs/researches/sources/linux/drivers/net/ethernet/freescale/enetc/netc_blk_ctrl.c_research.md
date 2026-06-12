# Research: sources/linux/drivers/net/ethernet/freescale/enetc/netc_blk_ctrl.c

## Purpose
This file implements the NXP NETC block-control platform driver for i.MX94/i.MX95. It pre-initializes shared NETC blocks such as NETCMIX, IERB, PRB, link protocol selection, LDID/timer mapping, MDIO PHY address routing, warm reset/lock sequencing, debugfs, and child device population.

## Important APIs and Data Structures
- `struct netc_blk_ctrl` stores PRB, IERB, and NETCMIX mappings plus device info and debugfs state.
- `struct netc_devinfo` selects platform-specific NETCMIX and IERB init callbacks.
- `netc_blk_ctrl_probe()` maps resources, runs platform initialization, locks IERB, creates debugfs, and populates child devices.
- `imx95_netcmix_init()` / `imx94_netcmix_init()` configure link protocols from child PCI device-tree nodes.
- `imx95_ierb_init()` / `imx94_ierb_init()` configure LDIDs/timer IDs and MDIO PHY addresses.
- PRB helpers manage IERB lock/unlock and warm-reset behavior.

## Control Flow
Probe allocates state, enables the optional IPG clock, matches platform data, maps named `ierb`, `prb`, and optionally `netcmix` resources, stores drvdata, initializes NETCMIX, initializes IERB with unlock-if-needed and lock-after-programming sequencing, checks PRB error status, creates debugfs, then calls `of_platform_populate()` so dependent NETC children probe only after block control is ready.

i.MX95 NETCMIX setup starts from default MII protocol values, walks nested child nodes looking for ENETC PCI compatible nodes, parses BDF and PHY mode, updates link MII protocol registers, and hard-codes link 2 SERDES/SXGMII settings. i.MX94 setup maps ENETC BDFs to link IDs, programs link config, and selects ENETC0 for a shared parallel interface.

IERB setup writes platform-specific LDID/timer routing and derives MDIO PHY addresses from ENETC/EMDIO child nodes while rejecting duplicate PHY addresses between central EMDIO and port MDIO.

## Dependencies
- Uses `linux/fsl/netc_global.h` `netc_read()` / `netc_write()` wrappers.
- Relies on device-tree child topology, PCI `reg` cells, `phy-mode`, `ptp-timer`, and named resources.
- Uses clock, debugfs, platform-device, OF population, and PHY constants.

## Integration Points
- Matched by `nxp,imx95-netc-blk-ctrl` and `nxp,imx94-netc-blk-ctrl`.
- Child ENETC, EMDIO, and timer devices depend on this driver finishing before they probe.
- Register programming here affects ENETC4 PF link mode, MDIO address routing, PTP timer selection, and function LDIDs.
- Debugfs exposes PRB lock/state/error bits under `netc_blk_ctrl/prb`.

## Risks
- Device-tree parsing is deeply topology-dependent; unexpected child layout or BDF values cause `-EINVAL`.
- IERB lock/unlock polling has finite timeouts; failure blocks child device population.
- Duplicate PHY address detection only compares against parsed EMDIO masks and port MDIO nodes.
- Platform-specific hard-coded LDID and link mappings must stay aligned with SoC integration.
- Resume behavior is mentioned in comments, but this file does not show explicit PM callbacks in the listed code.

## Test and Build Signals
- Build should cover OF, debugfs-enabled and disabled, and both i.MX94/i.MX95 match data.
- Runtime tests should verify probe ordering, child population, NETCMIX link protocol programming for each phy-mode, IERB lock status, duplicate PHY detection, PTP timer routing, debugfs output, and remove depopulation.
