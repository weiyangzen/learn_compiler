# Research: sources/linux/drivers/usb/renesas_usbhs/common.c

## Purpose

This file is the Renesas USBHS platform-driver core. It owns MMIO access helpers, common system/bus/request operations, default pipe layouts, power and hotplug orchestration, OF/platform matching, probe/remove, and system suspend/resume.

## Important APIs/Data Structures

Exported in-driver helpers include `usbhs_read()`, `usbhs_write()`, `usbhs_bset()`, `usbhs_pdev_to_priv()`, `usbhs_get_id_as_gadget()`, system control helpers, USB request get/set helpers, bus reset/SOF/speed helpers, `usbhs_vbus_ctrl()`, `usbhs_set_device_config()`, `usbhs_xxxsts_clear()`, and `usbhsc_schedule_notify_hotplug()`.

The central object is `struct usbhs_priv`, defined in `common.h`, which stores mapped registers, IRQ, callbacks, driver parameters, delayed hotplug work, current module/pipe/FIFO state, optional extcon, PHY, reset control, clocks, and spinlock.

## Control Flow

Probe obtains platform info from OF match data or platform data, maps registers, reads extcon/reset resources, copies driver parameters, fills default pipe configuration and DMA threshold defaults, initializes runtime PM/clocks, probes pipe/FIFO/module subsystems, deasserts reset, calls platform hardware initialization and PHY reset callbacks, and schedules initial hotplug detection. Depending on `runtime_pwctrl`, it either powers the controller continuously and enters autonomy mode or defers power to hotplug state.

Hotplug work reads VBUS and ID state through callbacks/module-info helpers. Cable insertion selects host or gadget mode with `usbhs_mod_change()`, powers on when needed, initializes bus state, and calls the current module's `start`. Cable removal stops the module, resets bus state, powers off when needed, clears current mode, and requests PHY reset.

Suspend stops the active module, powers off if needed, and asserts reset. Resume deasserts reset, restores power/autonomy state, resets the PHY, and schedules hotplug detection.

## Dependencies

The file depends on platform devices, OF matching, runtime PM, clocks, resets, GPIO descriptors, extcon, sysfs/device APIs, and the listed `mod.c`, `pipe.c`, `fifo.c`, and SoC platform-info files. It also depends on `linux/usb/renesas_usbhs.h` for platform callbacks and driver parameters.

## Integration Points

`common.c` calls into SoC callbacks from `rcar2.c`, `rcar3.c`, `rza.c`, and related files through `renesas_usbhs_platform_info`. It initializes `pipe.c`, `fifo.c`, and `mod.c`, then delegates actual host/gadget operation to the active module. Device tree compatibles select the SoC platform info, and extcon can enforce cable-role consistency before hotplug starts a mode.

## Risks

Power control is split between runtime PM, optional multiple clocks, reset controls, platform callbacks, and hotplug state; imbalance can leave registers inaccessible or clocks enabled. `platform_set_drvdata()` happens after module probe, while some callbacks expect it later. Cold-plug and IRQ-driven hotplug are asynchronous, so mode changes must tolerate delayed work after remove or suspend. Default pipe configuration is filled from flags, so SoC parameter mistakes affect every later endpoint allocation.

## Test/Build Signals

Build coverage requires all always-linked Renesas USBHS objects and optional host/gadget symbols. Runtime signals include successful `usbhs_pipe_probe()`, `usbhs_fifo_probe()`, `usbhs_mod_probe()`, reset deassertion, platform hardware init, "probed" logging, and hotplug work selecting a valid mode. Hardware testing should cover cold plug, cable removal, suspend/resume, extcon role mismatch, runtime power-control and autonomy modes, and SoC-specific callbacks.
