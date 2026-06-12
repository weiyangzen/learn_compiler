# Research: sources/linux/drivers/staging/rtl8723bs/include/osdep_intf.h

## Purpose
Declares OS-dependent adapter, netdev, driver-thread, unload, suspend/resume, and IPS power transition entry points.

## Important APIs/Data Structures
Key functions include `devobj_init`, `devobj_deinit`, `rtw_init_drv_sw`, `rtw_free_drv_sw`, `rtw_reset_drv_sw`, `rtw_dev_unload`, `rtw_start_drv_threads`, `rtw_stop_drv_threads`, `rtw_cancel_all_timer`, `rtw_init_netdev_name`, `rtw_init_netdev`, `rtw_unregister_netdevs`, `rtw_recv_select_queue`, `rtw_ips_dev_unload`, `rtw_ips_pwr_up`, `rtw_ips_pwr_down`, `rtw_drv_register_netdev`, `rtw_ndev_destructor`, `rtw_suspend_common`, `rtw_resume_common`, and `netdev_open`.

## Control Flow
Probe/allocation code creates a device object and adapter software state, initializes netdevs, starts worker threads, and registers the network device. Remove/suspend paths stop threads, cancel timers, unload hardware, unregister netdevs, and free software state. IPS paths power the device up/down while preserving enough state to resume.

## Dependencies
Depends on Linux `net_device` and `sk_buff` plus driver `adapter` and `dvobj_priv` types. It coordinates with service primitives in `osdep_service*.h`.

## Integration Points
This is the OS-facing lifecycle boundary for HAL init, command thread, TX/RX threads, power-control state, and network stack registration.

## Risks
Lifecycle ordering is critical. Timers, threads, netdevs, and HAL state must not outlive their backing adapter. Suspend/resume and IPS paths can race with TX/RX or cfg80211 operations.

## Test/Build Signals
Build/link coverage must resolve all OS-dependent functions. Runtime signals include clean probe/remove, `ifconfig`/`ip link` open, suspend/resume, IPS entry/leave, and no use-after-free during unload.
