# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_pf.c

## Purpose
This file implements the legacy ENETC PF PCI driver. It initializes PF hardware, partitions resources for PF/VFs, configures MAC/VLAN/RFS/RSS/QoS features, manages SR-IOV and VF mailbox commands, integrates phylink/PCS, and registers the PF netdevice.

## Important APIs and Data Structures
- `enetc_pf_probe()` / `enetc_pf_remove()` are the PCI driver lifecycle.
- `enetc_psi_create()` / `enetc_psi_destroy()` set up and tear down the PF SI and command ring before netdevice creation.
- `enetc_ndev_ops` defines PF netdevice operations.
- `enetc_mac_phylink_ops` handles phylink MAC callbacks.
- `enetc_pf_ops` provides common PF callbacks for MAC get/set, PCS create/destroy, and PSFP enable.
- `struct enetc_pf` tracks VFs, MAC filters, VLAN state, phylink state, and port capabilities.

## Control Flow
Probe first tries to register with the LS1028A IERB platform driver, creates the PSI through core PCI setup and legacy CBDR setup, clears RFS/RSS memory, initializes PF private state and VF locks, sets MAC addresses, configures the port, reads SI capabilities, allocates/configures netdevice resources, allocates MSI-X, reads PHY mode, creates MDIO/PCS/phylink, and registers the netdevice.

Port configuration sets MAC frame size and RX FIFO behavior, configures SI ring counts and VLAN settings for PF/VFs, sets a random RSS key, divides RFS entries among PF/VFs, enables VLAN promiscuous mode for all SIs, and enables the port.

RX mode updates program exact-match or hash MAC filters for PF SI0. SR-IOV configuration allocates/free PF-side message mailboxes and toggles PCI SR-IOV. VF mailbox command handling currently supports VF requests to set their primary MAC unless the PF already pinned the VF MAC.

Phylink callbacks configure MAC mode, force RGMII speed/duplex when no in-band negotiation is used, configure pause thresholds, update Qbv speed, update QBU link state, and enable/disable MAC RX/TX.

## Dependencies
- Depends on common PF helpers, IERB API, command ring helpers, QoS/ethtool/core ENETC helpers, phylink, PCS Lynx, OF, PCI, and SR-IOV support.
- Uses `enetc_hw.h` register definitions and descriptor commands.
- VF mailbox handling pairs with `enetc_msg.c` and `enetc_vf.c`.

## Integration Points
- PCI ID `ENETC_DEV_ID_PF` binds this driver.
- Exports `enetc_set_ptcmsdur()`, `enetc_reset_ptcmsdur()`, and `enetc_msg_handle_rxmsg()` for QoS/message users.
- The PCI fixup `enetc_fixup_clear_rss_rfs()` clears RSS/RFS memory even for disabled DT functions.
- Netdevice TC setup routes mqprio, taprio, CBS, ETF, and PSFP requests into QoS helpers.

## Risks
- Probe has many staged allocations; unwind order must remain consistent with resource ownership.
- VF resource partitioning assumes `pf->total_vfs` is sane when dividing rings/RFS entries.
- MAC filtering falls back from exact match to hash filtering, with collision risk.
- SR-IOV mailbox policy must serialize PF-set MAC state against VF requests.
- IERB registration failure is a warning except defer, so misconfigured DT can leave FIFO settings suboptimal.
- PCI fixup probes disabled devices temporarily; regressions can affect boot-time PCI behavior.

## Test and Build Signals
- Build with and without `CONFIG_PCI_IOV` to cover SR-IOV paths and stubs.
- Runtime tests should cover PF probe/remove, failed probe unwind, phylink modes, VF enable/disable, VF MAC/vlan/spoofchk ndo operations, mailbox MAC requests, VLAN filtering toggles, loopback, TC offloads, RFS/RSS initialization, and disabled-DT PCI fixup behavior.
