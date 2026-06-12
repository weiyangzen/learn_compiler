# Research: sources/linux/drivers/net/ethernet/wangxun/txgbevf/txgbevf_main.c

## Purpose
This file implements PCI probe/remove and netdev setup for WangXun TXGBE virtual functions. It relies heavily on the shared `libwx` VF infrastructure for mailbox negotiation, reset, interrupts, queue setup, netdev operations, ethtool hooks, and power management.

## Important APIs/Data Structures
- PCI table: `txgbevf_pci_tbl` for SP1000, WX1820, and Amber Lite VF IDs.
- Netdev operations: `txgbevf_netdev_ops` delegates open/close/xmit/MAC programming to `wxvf_*`, `wx_xmit_frame()`, and `wx_set_mac_vf()`.
- Initialization helpers: `txgbevf_set_num_queues()`, `txgbevf_init_type_code()`, and `txgbevf_sw_init()`.
- Driver lifecycle: `txgbevf_probe()`, `txgbevf_remove()`, `txgbevf_driver`, `txgbevf_pm_ops`, and `module_pci_driver()`.

## Control Flow
Probe enables the PCI memory device, sets a 64-bit DMA mask, requests BAR regions, allocates a multi-queue Ethernet netdev, maps BAR0 and BAR4, installs ethtool/netdev ops, runs VF software initialization, configures features and service work, initializes interrupts, fetches firmware version, registers the netdev, stores PCI drvdata, and stops TX queues. Software initialization initializes common `wx` state, mailbox state, VF reset/API negotiation, MAC address selection, queue/ring/work defaults, adaptive interrupt settings, and device-family feature flags. Removal delegates to `wxvf_remove()`.

## Dependencies
- Linux PCI, DMA, module, netdevice, etherdevice, and string APIs.
- WangXun shared `libwx` headers for common hardware, mailbox, VF, ethtool, and netdev handling.
- Local constants from `txgbevf_type.h`.

## Integration Points
- Integrates with the PF through mailbox calls such as `wx_get_queues_vf()`, `wx_reset_hw_vf()`, `wx_init_hw_vf()`, and `wx_negotiate_api_vf()`.
- Hands queue count selection to the shared stack via `wx->set_num_queues`.
- Uses shared VF suspend/resume/shutdown/remove functions for lifecycle consistency with other WangXun VFs.

## Risks
- VF initialization depends on PF mailbox readiness; probe fails if the PF remains in reset.
- Error unwinding manually frees `vfinfo`, RSS key, and MAC table after partial shared initialization, so ownership changes in `libwx` can create double-free or leak risks.
- Queue count depends on PF API version and online CPU count; mismatches may reduce RSS or traffic-class behavior.

## Test/Build Signals
- Build requires `CONFIG_TXGBE` and all referenced `libwx` VF helpers.
- Runtime signals include successful PCI binding, valid or randomized MAC address assignment, BAR0/BAR4 mapping, interrupt scheme setup, VF mailbox API negotiation, and `register_netdev()` success.
