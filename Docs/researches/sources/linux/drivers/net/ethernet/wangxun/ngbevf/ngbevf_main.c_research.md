# Research: sources/linux/drivers/net/ethernet/wangxun/ngbevf/ngbevf_main.c

## Purpose
`ngbevf_main.c` is the PCI/netdevice driver for Wangxun 1GbE virtual functions. It binds VF PCI IDs, initializes shared VF state, installs netdevice operations, registers the netdevice, and delegates most runtime behavior to shared `wxvf_*` helpers.

## important APIs/data structures
The file defines `ngbevf_pci_tbl`, `ngbevf_netdev_ops`, `ngbevf_driver`, `ngbevf_set_num_queues()`, `ngbevf_sw_init()`, `ngbevf_probe()`, and `ngbevf_remove()`. It uses `struct wx`, VF constants from `ngbevf_type.h`, shared mailbox state, and common VF ethtool/netdevice helpers.

## control flow
Probe enables the PCI memory device, configures DMA, requests BARs, allocates a one-queue netdevice, maps MMIO, installs ethtool and netdevice ops, runs `ngbevf_sw_init()`, initializes service and interrupts, fetches PF firmware version, registers the netdevice, stores drvdata, and stops Tx queues. Software init calls shared `wx_sw_init()`, initializes VF mailbox parameters, resets hardware through the PF, negotiates API, installs MAC address or random fallback, sets queue/ring/work limits, and assigns the queue-count callback.

## Dependencies
Dependencies include Linux module, PCI, netdevice, string, ethernet APIs, shared `wx_type.h`, `wx_hw.h`, `wx_lib.h`, `wx_mbx.h`, `wx_vf.h`, `wx_vf_common.h`, `wx_ethtool.h`, and `ngbevf_type.h`.

## integration points
The driver integrates with the PF through VF mailbox reset/API/version flows. Netdevice operations call shared `wxvf_open()`, `wxvf_close()`, `wx_xmit_frame()`, and `wx_set_mac_vf()`. PM and shutdown use shared VF helpers.

## Risks
Probe depends on the PF being up enough to answer reset; otherwise `ngbevf_sw_init()` fails with a PF reset-state message. The driver supports only one Tx/Rx queue and one MSI-X vector, so any PF queue advertisement must be clamped. Cleanup relies on shared remove/free functions to release allocated shared state.

## test/build signals
Build signal is `ngbevf_main.o` in the VF Makefile. Runtime signals include VF PCI ID binding, successful mailbox reset/API negotiation, valid or random MAC assignment, `register_netdev()`, open/close traffic, and suspend/resume callbacks.
