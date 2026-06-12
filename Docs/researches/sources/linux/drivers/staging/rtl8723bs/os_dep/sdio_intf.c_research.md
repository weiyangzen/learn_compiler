# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/sdio_intf.c

## Purpose
`sdio_intf.c` is the rtl8723bs SDIO bus driver. It registers the SDIO device IDs, implements probe/remove and PM callbacks, initializes the shared device object and primary adapter, binds SDIO interface operations into the generic driver, allocates IRQs, and starts/stops HAL interrupts.

## Important APIs/Data Structures
- `sdio_ids[]` lists supported Realtek SDIO device IDs and is exported through `MODULE_DEVICE_TABLE`.
- `rtl8723bs_sdio_driver` binds probe, remove, name, IDs, and PM callbacks.
- `sd_sync_int_hdl()` is the claimed SDIO interrupt callback that delegates to `sd_int_hdl()`.
- `sdio_alloc_irq()` and `sdio_free_irq()` claim/release SDIO IRQ ownership.
- `sdio_init()` enables the SDIO function, sets a 512-byte block size, and records block-mode settings.
- `sdio_deinit()` disables the function and releases IRQ if still allocated.
- `sdio_dvobj_init()` and `sdio_dvobj_deinit()` manage `struct dvobj_priv` plus `struct sdio_data`.
- `rtw_sdio_if1_init()` and `rtw_sdio_if1_deinit()` allocate/free the primary adapter and all driver-facing state.
- `rtw_drv_init()`, `rtw_dev_remove()`, `rtw_sdio_suspend()`, and `rtw_sdio_resume()` are bus lifecycle callbacks.

## Control Flow
Module init registers `rtl8723bs_sdio_driver`. On probe, `rtw_drv_init()` creates the device object, initializes the SDIO function, allocates the primary adapter and netdevice, sets HAL and interface callbacks, initializes I/O operations through `sdio_set_intf_ops`, reads chip information, initializes driver software, allocates cfg80211 state, configures the MAC address, registers the netdevice, and claims SDIO IRQs. Failures unwind adapter and device-object setup.

The SDIO IRQ handler records the current thread with `rtw_sdio_set_irq_thd()` so nested SDIO I/O can avoid reclaming the host, calls the driver's interrupt handler, then clears the marker. Remove unregisters netdevices, detects surprise removal, denies power save, forces active power settings, notifies bluetooth coexistence, deinitializes the adapter, and deinitializes the SDIO device object. Suspend and resume delegate most policy to `rtw_suspend_common()` and `rtw_resume_common()`.

## Dependencies
The file depends on Linux SDIO core APIs, module registration, device PM operations, jiffies, `drv_types.h`, `hal_btcoex.h`, and many rtl8723bs lifecycle helpers from OS, HAL, cfg80211, power, and SDIO operation layers.

## Integration Points
`os_intfs.c` supplies `devobj_init()`, netdevice registration, driver software lifecycle, suspend/resume common code, and unload handling. `sdio_ops_linux.c` uses `rtw_sdio_set_irq_thd()` to coordinate host-claim behavior. HAL code is reached through `rtw_set_hal_ops()`, `rtw_hal_read_chip_version()`, `rtw_hal_chip_configure()`, and interrupt enable/disable calls.

## Risks
- Probe has many failure points; missing an unwind step can leak netdevices, wiphy objects, HAL data, or SDIO drvdata.
- `sdio_deinit()` can release IRQ directly when `irq_alloc` is set; callers must avoid double-release with `sdio_free_irq()`.
- The interrupt handler depends on `dvobj->if1` being valid and drvdata remaining stable during removal.
- Surprise removal detection and `bSurpriseRemoved` transitions affect later I/O behavior.

## Test/Build Signals
- Build tests should validate SDIO PM callback signatures and device ID table registration.
- Probe/remove tests should cover successful attach, failure after each major initialization step, and repeated module load/unload.
- IRQ tests should verify interrupt claim/release and host-claim avoidance from the IRQ thread.
- Suspend/resume tests should cover both already-stopped adapters and active STA/AP operation.
