# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_debugfs.c

## Purpose
Provides debugfs inspection for NFP netdev queue state. It creates per-device/per-vNIC directories and exposes RX, TX, and XDP queue files that dump ring descriptors, host/device pointers, DMA addresses, and buffer state while the device is running.

## Important APIs/Data Structures
- `nfp_net_debugfs_create()` and `nfp_net_debugfs_destroy()` manage the top-level `nfp_net` debugfs directory.
- `nfp_net_debugfs_device_add()` creates a PCI-device directory.
- `nfp_net_debugfs_vnic_add()` creates `queue/rx`, `queue/tx`, and `queue/xdp` files for each vNIC vector.
- `nfp_net_debugfs_dir_clean()` recursively removes debugfs directories.
- Show handlers use `struct nfp_net_r_vector`, `nfp_net_rx_ring`, `nfp_net_tx_ring`, and datapath `print_tx_descs` hooks.

## Control Flow
Debugfs reads take `rtnl_lock()`, validate the vector/ring and `nfp_net_running()`, snapshot host and queue-controller pointers, then print ring entries. RX output branches between normal `rxbufs` and AF_XDP `xsk_rxbufs`; TX and XDP output share `__nfp_tx_q_show()` with an `is_xdp` selector.

## Dependencies
Uses Linux debugfs/seq_file support, rtnetlink locking, NFP queue-controller pointer readers, and the datapath ops exposed by `nfp_net_dp.h`.

## Integration Points
PF and VF probe paths call device/vNIC add helpers after `nfp_net_init()`. Cleanup paths call `nfp_net_debugfs_dir_clean()` before freeing ring and netdev state. Datapath implementations provide descriptor printing through `nfp_net_debugfs_print_tx_descs()`.

## Risks
The file exposes live DMA/ring internals and therefore must hold RTNL and tolerate partially initialized or stopped devices. Debugfs creation is optional; callers must handle `IS_ERR_OR_NULL(nfp_dir)`. XSK versus page-frag ring state must be printed from the correct backing array.

## Test/Build Signals
Build checks cover debugfs fops and datapath print hook availability. Runtime signals include `/sys/kernel/debug/nfp_net/<pci>/vnic*/queue/*` files appearing, reads not racing teardown, and queue dumps showing coherent pointer markers for running devices.
