# Research: sources/linux/drivers/net/ethernet/sfc/efx_common.c

## Purpose
Implements shared SFC driver support for reset workqueues, MAC reconfiguration, feature changes, link reporting, MTU changes, hardware monitoring, datapath start/stop, port start/stop, stats, reset sequencing, structure/I/O initialization, MCDI logging, PCI error recovery, encapsulation offload validation, and representor attach/detach.

## Important APIs/Data Structures
- Reset infrastructure: `efx_create_reset_workqueue()`, `efx_schedule_reset()`, `efx_reset()`, `efx_reset_down()`, and `efx_reset_up()`.
- MAC/netdev controls: `efx_mac_reconfigure()`, `efx_set_mac_address()`, `efx_set_rx_mode()`, `efx_set_features()`, `efx_change_mtu()`, and `efx_link_status_changed()`.
- Datapath controls: `efx_start_all()`, `efx_stop_all()`, and internal start/stop datapath/port helpers.
- Initialization: `efx_init_struct()`, `efx_fini_struct()`, `efx_init_io()`, and `efx_fini_io()`.
- Error handlers are exported as `efx_err_handlers`.

## Control Flow
Start paths enable the port, calculate RX buffer geometry, update fixed features, start channels and PTP, wake TX queues, schedule monitoring, poll link, and start stats. Stop paths pull final stats, stop port work, disable TX, stop PTP and channels. Reset scheduling maps reset reasons to methods, sets pending bits, switches MCDI to polling, and queues work. Reset execution detaches the netdev, quiesces or delegates EF100-specific reset handling, calls NIC-type reset/init hooks, restores filters/RSS/vswitching, restarts datapath, or disables the netdev on failure. PCI error recovery marks recovering state, stops software paths, requests slot reset, then performs a full reset on resume.

## Dependencies
- Channel operations from `efx_channels.h`, RX/TX helpers, NIC type callbacks, MCDI, MCDI port operations, selftest, I/O, and representor support.
- Kernel workqueues, PCI, DMA, netdevice feature, GRE/UDP tunnel, RTNL, locking, and optional EEH/MCDI logging facilities.

## Integration Points
- Called by netdev ops in `efx.c`, ethtool ring/feature/MTU paths, PCI probe/remove, PM, watchdog, and NIC error handling.
- Coordinates with `efx_channels.c` for datapath start/stop and with NIC-specific callbacks for hardware init/reset/filter/stat work.
- Uses `efx_detach_reps()` and `efx_attach_reps()` to mirror PF detach/attach into VF representors.

## Risks
- Reset lock ordering spans RTNL, `mac_lock`, `filter_sem`, RSS lock, interrupts, and channel teardown; ordering mistakes can deadlock or race datapath users.
- RX buffer sizing must remain consistent with XDP headroom/tailroom, MTU, prefix size, padding, and scatter support.
- `efx_fini_io()` avoids disabling PCI when VFs are assigned, so cleanup behavior differs by SR-IOV state.
- Encapsulation offload filtering must conservatively reject unsupported GRE/UDP tunnel packets to avoid hardware checksum/TSO corruption.

## Test/Build Signals
- Build coverage validates optional EEH, MCDI logging, RFS, representor, and PCI error handler branches.
- Runtime validation includes open/stop, MTU changes with/without XDP, feature toggles, watchdog reset, MCDI timeout reset, PCI error recovery, suspend/resume, tunnel offload checks, and representor detach/attach behavior.
