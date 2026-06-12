# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192du/sw.c

## Purpose
This file is the RTL8192DU USB driver registration and software-initialization unit. It allocates per-device/shared software state, requests firmware, wires device-specific callbacks into rtlwifi HAL/USB configuration structures, declares USB IDs, and registers the Linux USB driver module.

## Important APIs/Data Structures
- Shared data helpers: `rtl92du_get_other_intf()`, `rtl92du_init_shared_data()`, and `rtl92du_deinit_shared_data()`.
- Software lifecycle: `rtl92du_init_sw_vars()` and `rtl92du_deinit_sw_vars()`.
- `rtl8192du_hal_ops` maps rtlwifi operations to RTL8192DU implementations for initialization, TX/RX descriptors, interrupts, channel/bandwidth, power, security, firmware H2C, and calibration.
- `rtl92du_interface_cfg` defines USB RX/TX behavior and TX aggregation/endpoint callbacks.
- `rtl92du_hal_cfg` names the device and maps generic rtlwifi register indices to RTL8192D register constants.
- `rtl8192d_usb_ids` lists supported vendor/product IDs.

## Control Flow
Probe enters `rtl8192du_probe()`, which delegates to `rtl_usb_probe()` with `rtl92du_hal_cfg`. During rtlwifi software initialization, `rtl92du_init_sw_vars()` allocates or shares dual-interface state, initializes dynamic-management defaults, selects an initial channel by band, configures power-save flags from module parameters, allocates a firmware buffer, and starts asynchronous firmware loading with `request_firmware_nowait()`.

On teardown, `rtl92du_deinit_sw_vars()` frees the firmware buffer and calls `rtl92du_deinit_shared_data()`. Shared data is freed only if the other USB interface is absent or already disconnected, preventing double-free across the dual-interface device.

## Dependencies
- Includes rtlwifi USB/core/base headers, common RTL8192D firmware/hardware/PHY/TRX headers, and local PHY/DM/HW/TRX/LED headers.
- Depends on Linux USB/module APIs, firmware loader APIs, and mac80211 hardware structures.
- Uses callbacks implemented in other local RTL8192DU files plus common RTL8192D files.

## Integration Points
- Defines the module entry via `module_usb_driver(rtl8192du_driver)`.
- Connects `phy.c`, `trx.c`, `dm.c`, `hw.c`, and `led.c` functions into `rtl_hal_ops`.
- `rtl92du_init_shared_data()` coordinates calibration curve arrays and mutexes between two USB interfaces on the same device.
- Module parameters `swenc`, `debug_level`, `ips`, `swlps`, and `debug_mask` feed rtlwifi behavior.

## Risks
- Shared allocations are reference-like but not explicitly refcounted; disconnect/probe ordering must match assumptions around `usb_get_intfdata()`.
- If firmware request fails after shared data allocation, the firmware buffer is freed but shared data is not deinitialized in that error path.
- HAL ops point to many external functions; signature drift in common RTL8192D code will break build or behavior.
- Initial channel is inferred from current band before full runtime channel selection.

## Test/Build Signals
- Build signal: `CONFIG_RTL8192DU` module must link all referenced callbacks and USB ID table support.
- Runtime signals include successful probe for supported IDs, successful asynchronous load of `rtlwifi/rtl8192dufw.bin`, clean unload/disconnect for one or both interfaces, and no shared-data double-free.
- Functional checks should cover TX path callbacks, channel changes, RF power transitions, and both single-interface and dual-interface device layouts.
