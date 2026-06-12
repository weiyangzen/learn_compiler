# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/cgx.c

## Purpose
Implements the Marvell CGX/RPM MAC driver used by the RVU Admin Function. It handles PCI probe/remove, LMAC discovery, register access, DMAC filtering, link and FEC firmware commands, link event interrupts, statistics, pause/PFC/PTP configuration, loopback, and MAC operation registration.

## Important APIs/Data Structures
- Global `cgx_list` tracks probed CGX/RPM devices.
- `cgx_mac_ops` provides the CGX implementation of `struct mac_ops`; RPM devices receive ops from `rpm_get_mac_ops()`.
- Discovery APIs include `cgx_get_cgxcnt_max()`, `cgx_get_pdata()`, `cgx_get_lmac_cnt()`, `cgx_get_cgxid()`, `cgx_get_nr_lmacs()`, and `cgx_get_lmac_bmap()`.
- MAC/filter APIs include `cgx_lmac_addr_set/add/update/del/reset/get()`, `cgx_lmac_promisc_config()`, and DMAC register readers.
- Link/FW APIs include `cgx_fwi_cmd_send()`, `cgx_fwi_cmd_generic()`, `cgx_lmac_linkup_start()`, `cgx_set_link_mode()`, `cgx_set_fec()`, `cgx_get_fwdata_base()`, and `cgx_get_phy_fec_stats()`.
- Flow/stat APIs include RX/TX stats, stats reset, FEC stats, pause frame configuration, PFC configuration, PTP timestamping, RX/TX enable, and LMAC reset.

## Control Flow
Probe allocates and initializes a `struct cgx`, chooses CGX or RPM ops, enables PCI, maps BAR0, validates NIX mapping, allocates MSI-X vectors, initializes the link-up workqueue, adds the device to `cgx_list`, populates feature bits, and initializes each enabled LMAC. LMAC init allocates per-LMAC data, resource bitmaps, wait queues, locks, interrupt handlers, pause defaults, DMAC filter state, and verifies firmware version.

Firmware commands are serialized by `lmac->cmd_lock`. A request is written to `CGX_COMMAND_REG` with firmware ownership, then the caller waits for `cgx_fwi_event_handler()` to copy the response, clear pending state, and wake the wait queue. Asynchronous link-change events use the same interrupt path and call registered callbacks under `event_cb_lock`.

Remove destroys LMAC resources, unregisters interrupts, removes the CGX from the global list, frees IRQ vectors, releases PCI regions, and disables the device.

## Dependencies
Uses Linux PCI, MSI-X, IRQ, workqueue, mutex/spinlock/waitqueue, netdevice/etherdevice, ethtool link mode constants, PHY headers, and RVU bitmap helpers. It depends on `cgx.h`, `cgx_fw_if.h`, `rvu.h`, `lmac_common.h`, and RPM operations.

## Integration Points
RVU AF code uses this file as the MAC control layer for mailbox requests from PF/VF drivers. It maps physical LMACs to NIX through PKIND and P2X selection, supplies link status/events, programs DMAC filters for unicast/multicast/promiscuous modes, and exposes hardware features such as flow control, PTP, FEC, and loopback.

## Risks
- Firmware command timeout or ownership mismatch returns errors and can block link management.
- Link callback registration is protected, but consumers must handle events that may arrive before or after synchronous link commands.
- DMAC filter allocation uses per-LMAC bitmap partitioning; sequence ID or max-filter mistakes can program another LMAC's entries.
- RPM and CGX share many paths but differ by ops and register offsets, increasing risk of wrong offset use.
- Probe skips non-NIX-mapped CGX on non-CN20K devices; platform mapping data must be correct.

## Test/Build Signals
Build signals include successful AF module link with CGX/RPM symbols. Runtime signals include PCI probe logs, firmware version check success, link-up work execution, link-change interrupts, valid RX/TX/FEC stats, successful MAC address and promiscuous filter programming, and clean remove without IRQ or workqueue leaks.
