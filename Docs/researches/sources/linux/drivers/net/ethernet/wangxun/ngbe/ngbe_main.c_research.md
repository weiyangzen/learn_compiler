# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_main.c

## Purpose
`ngbe_main.c` is the main PCI/netdevice driver for Wangxun GbE PF devices. It handles PCI probe/remove/suspend/resume/shutdown, netdevice open/close, interrupt setup, SR-IOV integration, phylink connection, feature setup, and service work.

## important APIs/data structures
The module defines `ngbe_driver_name`, `ngbe_pci_tbl`, `ngbe_netdev_ops`, and `ngbe_driver`. Local lifecycle functions include `ngbe_sw_init()`, `ngbe_open()`, `ngbe_close()`, `ngbe_down()`, `ngbe_up()`, `ngbe_setup_tc()`, `ngbe_probe()`, and `ngbe_remove()`. Core state is `struct wx`, with ngbe constants from `ngbe_type.h`.

## control flow
Probe enables PCI memory, sets DMA mask, requests BARs, allocates `net_device`, maps MMIO, sets total VFs, initializes software state, checks flash/management, resets hardware, validates EEPROM, sets WOL and MAC filters, initializes service, interrupts, MDIO/phylink, and registers the netdevice. Open allocates rings, configures hardware, requests IRQs, connects PHY, sets queue counts, starts PTP, and brings the device up. Down/close stop phylink, disable queues/interrupts/VFs, reset filters, clean rings, and free resources.

## Dependencies
Dependencies include Linux PCI, netdevice, PHY, VLAN, module APIs, shared `wx_type.h`, `wx_hw.h`, `wx_lib.h`, `wx_ptp.h`, `wx_mbx.h`, `wx_sriov.h`, and local ngbe hardware/MDIO/ethtool headers.

## integration points
The PCI driver integrates with kernel PCI core, netdevice core, phylink/PHY, ethtool, PTP, WOL, and SR-IOV through `.sriov_configure = wx_pci_sriov_configure`. Interrupt paths call `wx_msg_task()` on VF mailbox causes.

## Risks
Probe has many staged resources and must unwind in exact reverse order. SR-IOV and phylink interactions require PF reset done and VF link notifications at the right time. The source snapshot shows duplicated `eicr = wx_misc_isb()` in `ngbe_misc_and_queue()` and an extra opening brace at `ngbe_shutdown()`, both important build/readability risk signals.

## test/build signals
Build signal is the `ngbe` module linking from its Makefile. Runtime signals include successful PCI probe, netdevice registration, `ip link set up/down`, phylink carrier, ethtool operations, PTP initialization, SR-IOV VF creation, suspend/resume, and clean remove.
