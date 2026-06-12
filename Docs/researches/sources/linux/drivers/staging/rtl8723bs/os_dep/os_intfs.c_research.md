# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/os_intfs.c

## Purpose
`os_intfs.c` owns the rtl8723bs Linux netdevice and driver software lifecycle. It exposes module parameters, loads them into `registry_priv`, allocates and registers netdevices, starts/stops driver threads, initializes/frees software subsystems, opens/closes the adapter, handles IPS power transitions, unloads hardware, and implements common suspend/resume flows.

## Important APIs/Data Structures
- Module parameters configure wireless mode, channel, power management, HT/AMPDU/STBC/LDPC settings, antenna options, roaming, 802.11d, interface name, transmit power policy, and multicast-to-unicast behavior.
- `loadparam()` copies module parameters into `struct registry_priv`.
- `rtw_netdev_ops` binds netdevice operations: open, stop, transmit, queue selection, MAC address setting, stats, init, and uninit.
- `rtw_init_netdev()`, `rtw_init_netdev_name()`, `rtw_drv_register_netdev()`, and `rtw_unregister_netdevs()` manage netdevice setup and registration.
- `rtw_start_drv_threads()` and `rtw_stop_drv_threads()` manage xmit, command, and SDIO xmit worker threads.
- `devobj_init()` and `devobj_deinit()` allocate and destroy the shared device object and its locks.
- `rtw_init_drv_sw()`, `rtw_reset_drv_sw()`, `rtw_cancel_all_timer()`, and `rtw_free_drv_sw()` manage command/event/MLME/xmit/recv/station/power/HAL software state.
- `netdev_open()`, `rtw_dev_unload()`, `rtw_suspend_common()`, and `rtw_resume_common()` control runtime and PM state.

## Control Flow
Probe-time code calls `devobj_init()`, then `rtw_init_netdev()` and `rtw_init_drv_sw()` from the SDIO interface path. Registering the netdevice assigns a name and MAC address before `register_netdev()`. When userspace opens the interface, `netdev_open()` serializes on `hw_init_mutex`, initializes HAL, starts driver threads, enables interface interrupts through `intf_start`, initializes cfg80211 wiphy details, starts dynamic checks, and wakes netdev queues.

On close, queues stop, power-save mode is exited, disassociation and disconnect indication are issued, association resources and scanned networks are freed, and scans are aborted. Full unload sets `bDriverStopped`, stops interrupts and threads, exits IPS if needed, halts/deinitializes hardware, and marks surprise removal. Suspend cancels timers, exits power save, stops command processing, frees association resources, unloads the device, and deinitializes the interface. Resume reinitializes the interface/IRQ, resets software state, reopens the netdevice, attaches the network device, and restores roaming or AP state.

## Dependencies
This file depends on `drv_types.h`, `hal_data.h`, `rtl8723b_xmit.h`, Linux module/netdevice APIs, kernel threads, timers, completions, and the Realtek MLME, command, event, transmit, receive, station, power-control, cfg80211, HAL, and bluetooth coexistence helpers.

## Integration Points
`sdio_intf.c` calls the device/netdev/software lifecycle functions during probe/remove/suspend/resume. `xmit_linux.c` supplies `rtw_xmit_entry()` for netdevice transmit. `ioctl_cfg80211.c` supplies cfg80211 wdev allocation and wiphy initialization used here. HAL hooks supplied by the bus layer are called through adapter function pointers such as `intf_start`, `intf_stop`, `intf_init`, and IRQ alloc/free callbacks.

## Risks
- Startup and teardown span many subsystems; partial initialization failures must unwind in the exact reverse order.
- `rtw_dev_unload()` marks `bSurpriseRemoved` after normal HAL deinit, which affects later I/O paths and must match legacy driver expectations.
- Thread termination relies on completions and polling of `cmdthd_running`; hangs are possible if a worker never reaches its termination completion.
- Module parameters are copied with limited validation, so invalid values can propagate into registry settings.
- Suspend paths return early after setting `bInSuspend` if the adapter is already stopped or removed, which makes state restoration assumptions important.

## Test/Build Signals
- Build tests should catch netdevice API signature drift, especially queue selection and stats hooks.
- Runtime tests should cover probe/register/open/close/remove, repeated open-close cycles, failure injection in HAL init and thread creation, and unregister while scan is pending.
- PM tests should cover suspend/resume while disconnected, connected STA, AP mode, and during scan/linking.
- Queue classification tests should verify IP DSCP to WMM queue mapping for transmit and receive.
