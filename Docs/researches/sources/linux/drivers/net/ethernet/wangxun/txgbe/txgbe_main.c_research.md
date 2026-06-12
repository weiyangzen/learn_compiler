# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_main.c

## Purpose
`txgbe_main.c` is the main PCI/netdevice driver for Wangxun 10/25/40GbE PF devices. It handles PCI probe/remove/shutdown, netdevice lifecycle, SR-IOV callback registration, feature setup, FDIR configuration, PTP startup, phylink startup, UDP tunnel offload programming, service work, and reset/reinit.

## important APIs/data structures
The module defines `txgbe_driver_name`, `txgbe_pci_tbl`, `txgbe_netdev_ops`, `txgbe_udp_tunnels`, and `txgbe_driver`. Important functions include `txgbe_sw_init()`, `txgbe_open()`, `txgbe_close()`, `txgbe_down()`, `txgbe_up()`, `txgbe_setup_tc()`, `txgbe_do_reset()`, `txgbe_probe()`, and `txgbe_remove()`. It uses shared `struct wx` and TXGBE-private `struct txgbe`.

## control flow
Probe enables PCI memory, configures DMA, requests BARs, allocates and maps the netdevice, sets SR-IOV total VFs, installs ethtool/netdev/UDP tunnel ops, initializes shared state, checks flash/management, resets hardware, sets features and MTU, validates EEPROM, installs MAC filter, initializes service and interrupts, reads EEPROM version, tests firmware host interface, allocates TXGBE private state, initializes FDIR and PHY, registers the netdevice, and reports PCIe link status. Open allocates resources, configures hardware, sets up misc and queue IRQs, sets queue counts, starts PTP, and completes link/interrupt/NAPI enablement.

## Dependencies
Dependencies include Linux module, PCI, netdevice, phylink, UDP tunnel, IP, VLAN APIs, shared `wx_type.h`, `wx_lib.h`, `wx_ptp.h`, `wx_hw.h`, `wx_mbx.h`, `wx_sriov.h`, and local TXGBE hardware, PHY, AML, IRQ, FDIR, and ethtool headers.

## integration points
The PCI driver integrates with netdevice, ethtool, PTP, SR-IOV (`wx_pci_sriov_configure()`), phylink/PHY, UDP tunnel offloads, FDIR/ATR, and AML module detection. VF state is synchronized on up/down through shared SR-IOV helpers.

## Risks
Probe and open have many staged resources, so unwind order is high risk. This snapshot contains duplicated comments/text in `txgbe_disable_device()` and `txgbe_close()` but those are mostly maintenance issues. FDIR filter cleanup is called on close, which means user-installed rules may not survive close/open unless recreated. `txgbe_close_suspend()` frees resources without freeing IRQs because it is intended only for shutdown/suspend flow after netif detach.

## test/build signals
Build signal is the `txgbe` module from the Makefile. Runtime validation includes PCI probe for listed IDs, EEPROM checksum and firmware host-interface success, netdevice up/down, MSI-X/misc IRQ operation, phylink carrier, PTP init, FDIR ntuple/ATR behavior, UDP tunnel port programming, SR-IOV VF creation/mailbox, and clean remove/shutdown.
