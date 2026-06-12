# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfp_net_main.c

## Purpose
Provides the PF-side main entry path for NFP net devices. It maps firmware resources, initializes the selected NFP app, allocates and initializes data/control vNICs, distributes MSI-X vectors, registers devlink/debugfs/shared-buffer integration, manages port-table refresh, and tears everything down on PCI removal.

## Important APIs/Data Structures
- `nfp_net_pci_probe()` and `nfp_net_pci_remove()` are the PF lifecycle entry points.
- `nfp_net_get_mac_addr()` sets netdev MACs from the NSP ETH table or generates a random address.
- `nfp_net_lr2speed()` and `nfp_net_speed2lr()` convert firmware link-rate IDs to ethtool speeds.
- `nfp_net_refresh_port_table_sync()`, `nfp_net_refresh_port_table()`, and `nfp_net_refresh_eth_port()` synchronize physical port state.
- Internal helpers allocate/free/init/clean vNICs, map/unmap control/QC/MAC/VF config resources, start/stop app control vNICs, and allocate/free IRQs.

## Control Flow
Probe validates the runtime symbol table, reads the number of data ports, maps vNIC/QC/MAC/VF resources, validates firmware ABI, selects queue stride, initializes the app and shared buffers/devlink params, creates debugfs, allocates vNICs, assigns MSI-X vectors, starts the app, initializes data vNICs, and registers devlink. Error labels unwind in reverse order. Remove unregisters devlink, cleans data vNICs, stops the app, unregisters params/shared buffers, frees IRQs/app resources, unmaps CPP areas, and cancels refresh work.

## Dependencies
Uses NFP core CPP/resource mapping, runtime symbols, NSP ETH table reads, app framework hooks, NFP net common allocation/init/cleanup, SR-IOV enable/disable hooks, devlink params/shared buffers, debugfs, and port helpers.

## Integration Points
This is the PF coordinator tying firmware resources to Linux netdevs. It installs physical port link callbacks, triggers representor resync after port refresh, passes control vNICs to apps, and exposes shared buffers through devlink. It also maps VF configuration memory used by `nfp_net_sriov.c`.

## Risks
Probe has many partial-initialization states; unwind ordering must match allocation order. Firmware ABI stride selection affects queue isolation and BAR offsets. Port-table refresh races with removal and therefore checks `pf->vnics` under devlink locking. A port config override can invalidate and remove vNICs/representors, so refresh callbacks must handle disappearing devices.

## Test/Build Signals
Build signals include all PF/app/devlink symbols resolving. Runtime signals include PF probe success, devlink registration, visible data vNICs, correct MSI-X assignment, successful app start/stop, shared-buffer registration when firmware advertises it, port refresh after NSP changes, and clean PCI remove without leaked debugfs/devlink/vNIC resources.
