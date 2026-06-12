# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_dtsec.c

## Purpose
This file implements support for dTSEC, the 1G FMan Ethernet MAC. It programs dTSEC registers, connects the MAC to phylink and TBI PCS handling, manages MAC address filters, exposes MAC operations through `struct mac_device`, and registers dTSEC interrupt handlers with the FMan core.

## Important APIs/Data Structures
The public entry point is `dtsec_initialization()`. Internal structures include the hardware `struct dtsec_regs`, configuration `struct dtsec_cfg`, and private `struct fman_mac` for dTSEC state. Key operation hooks installed into `struct mac_device` include promiscuous mode, address changes, multicast/unicast hash management, timestamp enablement, all-multicast mode, exception toggling, and phylink MAC operations. Hash tables are allocated through helpers from `fman_mac.h`.

## Control Flow
`dtsec_initialization()` installs MAC operation callbacks, allocates/configures private state through `dtsec_config()`, reads the `tbi-handle` node, finds the MDIO PCS device, advertises supported interfaces, sets phylink capabilities, and calls `dtsec_init()`. `dtsec_init()` validates settings, programs core dTSEC registers in `init()`, resets/configures the TBI control register, reports max frame length to FMan, allocates multicast and unicast hash tables, and registers error and timestamp interrupt callbacks. Link changes flow through phylink into `dtsec_mac_config()`, `dtsec_link_up()`, and `dtsec_link_down()`.

## Dependencies
The driver depends on Linux phylink, C22 PCS helpers, MDIO devices, OF phandles, big-endian MMIO accessors, delay helpers, and Ethernet address types. It calls FMan core APIs for revision, MAC reset, maximum-frame policy, frame-length registration, and interrupt registration. It also uses shared hash-table helpers and MAC exception definitions from `fman_mac.h`.

## Integration Points
The file integrates with `mac_device` by filling function pointers used by the higher DPAA Ethernet driver. It integrates with FMan IRQ dispatch through `fman_register_intr()` using `FMAN_MOD_MAC` and the MAC ID. It integrates with phylink by advertising supported interfaces and supplying a `struct phylink_pcs` for SGMII/1000BASE-X/2500BASE-X modes. Device tree integration requires a usable `tbi-handle`.

## Risks
dTSEC behavior is revision-sensitive and includes errata workarounds for lockups, pause timing, graceful stop, and reset behavior. Interrupt handling calls exception callbacks directly after masking and clearing events, so callback presence and ordering matter. Hash-table updates and hardware hash bucket state must stay consistent. The TBI PCS dependency can defer or fail probe if the MDIO device is not ready.

## Test/Build Signals
Build signals include phylink and MDIO API compatibility, correct `dtsec_mac_ops` signatures, and availability of shared FMan MAC helpers. Runtime signals include `FMan dTSEC version` logging, successful PCS lookup, correct link-up speed/duplex programming, working multicast/promiscuous filters, valid timestamp exception handling, and no reset or max-frame registration failures.
