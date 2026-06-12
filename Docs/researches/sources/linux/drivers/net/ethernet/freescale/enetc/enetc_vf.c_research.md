# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc_vf.c

## Purpose
This file implements the ENETC VF PCI driver. It probes VF functions, creates the VF netdevice, initializes SI resources and the command ring, supports basic netdevice operations, and sends mailbox commands to the PF for primary MAC changes.

## Important APIs and Data Structures
- `enetc_vf_probe()` / `enetc_vf_remove()` are PCI lifecycle callbacks.
- `enetc_ndev_ops` defines VF netdevice operations.
- `enetc_vsi_ops` provides legacy RSS table callbacks for the VF SI.
- `enetc_msg_vsi_send()` sends a DMA-backed mailbox message and waits for PF completion.
- `enetc_msg_vsi_set_primary_mac_addr()` builds the MAC-management command.
- `enetc_vf_netdev_setup()` initializes VF netdevice features and private state.

## Control Flow
Probe calls core PCI setup, sets revision and SI ops, reads driver data/SI capabilities, allocates a multiqueue Ethernet device, initializes common VF netdevice fields, initializes ring parameters, sets up a legacy command ring, allocates/configures SI resources, allocates MSI-X, registers the netdevice, and starts with carrier off.

Setting the VF MAC validates the address, allocates a coherent mailbox command, sends it through `ENETC_VSIMSGSNDAR*`, polls `ENETC_VSIMSGSR` until the PF clears the mailbox-busy bit, checks PF command status, and only then updates the local netdevice address.

Remove unregisters the netdevice, frees MSI-X and SI resources, tears down the command ring, frees the netdevice, removes PCI state, and frees any retained DMA mailbox buffer.

## Dependencies
- Uses core ENETC PCI/SI/ring/MSI-X/datapath helpers.
- Uses mailbox register definitions and command structs from `enetc_hw.h`.
- Pairs with PF-side message handling in `enetc_msg.c` and `enetc_pf.c`.
- Uses QoS mqprio and timestamp ndo helpers.

## Integration Points
- Bound to PCI ID `ENETC_DEV_ID_VF`.
- VF ethtool ops are selected through driver data in `enetc_set_ethtool_ops()`.
- RSS operations use the legacy command ring callbacks.
- PF SR-IOV enablement must allocate mailboxes before VF messages can succeed.

## Risks
- Mailbox send stores the DMA buffer in `si->msg` and frees the previous message; ownership must remain clear across failures and remove.
- If the PF mailbox is busy, the new DMA buffer is freed inside `enetc_msg_vsi_send()` and the caller must not access it.
- Probe forces `ENETC_REV_1_0`, so this VF path is legacy-specific.
- VF link state is initially carrier-off; link indication depends on behavior outside this file.
- Only mqprio TC setup is supported for VFs.

## Test and Build Signals
- Build should cover VF-only driver compilation and shared legacy command ring linkage.
- Runtime tests should cover VF probe/remove under SR-IOV, MAC-change success/failure/timeout, mailbox busy handling, RSS get/set, mqprio setup, hwtstamp ioctl support, and PF removal while VFs exist.
