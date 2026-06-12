# Research: sources/linux/drivers/phy/tegra/xusb.c

## Purpose

`xusb.c` is the shared Tegra XUSB pad controller driver. It owns platform-driver probe/remove, OF compatible dispatch, pad/lane/port object creation, device-tree parsing, generic lane mux programming, USB role-switch glue, power-management dispatch, and exported helper APIs used by Tegra USB controllers.

The SoC files (`xusb-tegra124.c`, `xusb-tegra210.c`, `xusb-tegra186.c`, and related variants) provide the hardware-specific `struct tegra_xusb_padctl_soc` tables and operation callbacks used by this generic core.

## Important APIs And Data Structures

`tegra_xusb_padctl_of_match` maps compatible strings to SoC descriptors such as `tegra124_xusb_padctl_soc`, `tegra210_xusb_padctl_soc`, `tegra186_xusb_padctl_soc`, `tegra194_xusb_padctl_soc`, and `tegra234_xusb_padctl_soc`.

Pad and lane setup is driven by `struct tegra_xusb_pad_soc`, `struct tegra_xusb_pad_ops`, `struct tegra_xusb_lane_soc`, and `struct tegra_xusb_lane_ops`. `tegra_xusb_pad_register()` creates one Linux PHY per enabled lane node and registers an OF PHY provider.

Port setup is driven by `struct tegra_xusb_port_ops` and the per-type counts in `struct tegra_xusb_padctl_soc`. USB2, ULPI, HSIC, and USB3 ports are represented by specialized structs declared in `xusb.h`.

The exported APIs include `tegra_xusb_padctl_get()/put()`, USB3 context save, HSIC idle, PHY sleepwalk enable/disable, PHY wake enable/disable, remote wake detection, USB3 LFPS detect control, VBUS override, UTMI port reset, UTMI pad power on/down, USB3 companion lookup, and PHY port-number lookup.

## Control Flow

Probe first checks for a `pads` child. If absent, it treats the device tree as deprecated and hands off to the legacy driver. Otherwise it matches the padctl compatible string, calls the selected SoC `probe` callback to allocate the padctl object, maps the main register resource, gets reset and global supplies, deasserts reset, enables supplies, then calls pad and port setup.

Pad setup iterates the SoC pad list. For each enabled pad node under `pads`, the SoC pad probe allocates its pad object and calls back into `tegra_xusb_pad_register()`. That function scans the pad's `lanes` child nodes, creates a Linux PHY for each enabled lane, lets the SoC lane probe parse `nvidia,function`, adds the lane to the global lane list, and registers an OF PHY provider for the pad.

After all pads are created, `tegra_xusb_pad_program()` writes mux bits for each lane with more than one function. It optionally calls lane IDDQ enable/disable callbacks around the mux write.

Port setup scans `ports` child nodes by type and index. Each enabled port is initialized as a device, assigned SoC port ops, mapped to a lane through those ops, parsed for port-specific properties, and added to the port list. USB2 ports parse `mode`, `nvidia,internal`, optional `usb-role-switch`, and `vbus` regulator. USB3 ports parse `nvidia,usb2-companion`, `nvidia,internal`, and `maximum-speed`.

If the SoC sets `need_fake_usb3_port`, USB2 OTG/peripheral ports without a real USB3 companion are assigned an unused USB3 port index. Finally every registered port's `enable` callback is invoked.

Remove unregisters ports and pads in reverse order, disables global supplies, asserts reset, and calls the SoC remove hook. Noirq suspend/resume dispatches to optional SoC callbacks.

## Dependencies

The file depends on `xusb.h` for all object layouts and callback contracts. It uses Linux platform driver, OF, PHY provider, regulator, reset, workqueue, USB role-switch, USB PHY, USB OTG, mailbox include, and Tegra fuse include infrastructure.

It depends on SoC files exporting the matching `tegra*_xusb_padctl_soc` symbols when the corresponding architecture config is enabled. It also depends on legacy entry points for backward-compatible device trees.

## Integration Points

Device-tree integration is central. The driver expects a pad controller node with `pads` and `ports` children, pad nodes with `lanes` children, lane nodes with `nvidia,function`, and port nodes named by type and index such as `usb2-0` or `usb3-1`.

Linux PHY consumers obtain lane PHYs through the pad OF PHY providers. USB role-switch integration creates a role switch and a USB PHY object for OTG/peripheral USB2 ports, schedules notifier work on role changes, and populates connector child devices below the port.

Tegra USB controller drivers integrate through exported padctl helpers. These wrappers translate from generic `struct phy *` or padctl handles to the SoC-specific lane, pad, or padctl callbacks.

## Risks

Object lifetime is split across Linux devices, PHY providers, devm allocations, explicit `kfree()`, and reverse-order list cleanup. Error paths must keep lane, pad, and port ownership balanced.

The pad and port names in device tree must match SoC lane and port tables exactly. A wrong name or unavailable node silently skips optional pads/ports, while a bad lane function makes lane setup fail.

Role-switch setup mutates `port->dev.driver` and assigns the lane PHY device's driver pointer as a workaround for USB role-switch ownership expectations. This is fragile around cleanup and future USB core changes.

Fake USB3 companion allocation is a policy layer in the generic core but is triggered by SoC data. Incorrect port availability in device tree can make OTG/peripheral setup fail or choose a surprising fake index.

Exported helper functions usually return `-ENOSYS`, `-ENOTSUPP`, or `-EOPNOTSUPP` when a SoC lacks a callback. Callers must not assume every Tegra generation supports wake, sleepwalk, LFPS, or UTMI reset.

## Test And Build Signals

Build signals include successful compilation with the selected Tegra SoC descriptors, correct OF match table entries under the configured architecture options, and no mismatches between `xusb.c` initializers and `xusb.h` structs.

Probe signals include modern device trees using `pads`, successful global regulator enablement, reset deassertion, pad/lane creation from enabled lane nodes, OF PHY providers registered, port devices created, and port enable callbacks completing.

Runtime signals include PHY lookup through OF phandles, correct lane mux programming, USB2 VBUS regulator acquisition, role-switch registration for peripheral/OTG modes, USB3 companion lookup returning expected values, and SoC-specific exported helpers dispatching to the intended callbacks.
