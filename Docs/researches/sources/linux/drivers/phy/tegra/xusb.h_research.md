# Research: sources/linux/drivers/phy/tegra/xusb.h

## Purpose

`xusb.h` is the private interface for the Tegra XUSB pad controller implementation. It defines the shared object model for lanes, pads, ports, and pad controllers, plus the callback contracts that SoC-specific files implement and the generic core consumes.

This header is the integration boundary between `xusb.c` and SoC implementations such as Tegra124, Tegra210, Tegra186, Tegra194, and Tegra234.

## Important APIs And Data Structures

Lane structures include `struct tegra_xusb_lane_soc`, `struct tegra_xusb_lane`, and typed wrappers for USB3, USB2, ULPI, HSIC, PCIe, and SATA lanes. `struct tegra_xusb_lane_ops` provides lane probe/remove, IDDQ control, sleepwalk, wake, and remote-wake callbacks.

Pad structures include `struct tegra_xusb_pad_soc`, `struct tegra_xusb_pad`, typed pad wrappers, and `struct tegra_xusb_pad_ops`. USB2, USB3, HSIC, PCIe, and SATA pads carry per-pad resources such as clocks, resets, PLLs, regulators, locks, and enable flags.

Port structures include `struct tegra_xusb_port`, typed USB2/ULPI/HSIC/USB3 port wrappers, `struct tegra_xusb_lane_map`, and `struct tegra_xusb_port_ops`. USB2 ports store mode, VBUS supply, internal flag, and fake USB3 companion index. USB3 ports store the companion USB2 port, context-save flag, internal and Gen2-disable flags, and saved equalization fields.

`struct tegra_xusb_padctl_soc` is the SoC descriptor consumed by the generic core. It lists available pads, port ops/counts by type, padctl ops, supply names, and SoC feature flags such as Gen2 support, fake USB3 port needs, tracking behavior, and low-power support.

`struct tegra_xusb_padctl` is the generic controller object with device, register base, reset, clock, supplies, lists of ports/lanes/pads, pad pointers by type, lock, enable count, and SoC descriptor.

## Control Flow

The header does not execute control flow directly, but it defines the dispatch graph. `xusb.c` creates a `tegra_xusb_padctl`, iterates `padctl->soc->pads`, calls pad ops to allocate pads, calls lane ops to allocate lanes, registers PHYs with `phy_ops`, creates ports using `padctl->soc->ports.*.ops`, and later dispatches exported helper calls to padctl or lane callbacks.

SoC files fill the descriptors and callbacks. Common inline casts allow callbacks to recover their typed wrappers from base pointers. Inline register helpers `padctl_readl()`, `padctl_writel()`, and `padctl_readl_poll()` centralize MMIO access and debug logging.

## Dependencies

The header depends on Linux I/O accessors, polling helpers, mutexes, workqueues, USB charger/role/OTG types, PHY provider types, platform device declarations, regulator declarations, clocks, resets, device nodes, and list/device infrastructure pulled in by included headers or source files.

It conditionally declares external SoC descriptors based on architecture configuration symbols. The matching source files must export those symbols when the generic OF match table references them.

## Integration Points

Internal integration points are the functions declared for `xusb.c` and SoC files: lane parsing, lane checks, pad init/register/unregister, lane and port lookup, typed USB2/USB3 lookup, port release/remove helpers, and legacy probe/remove entry points.

External integration is indirect. Other Tegra USB code includes public PHY headers for exported padctl helpers, while this private header gives the implementation side enough state to route those helpers to SoC-specific callbacks.

The header's SoC feature flags let shared code alter behavior without adding per-SoC branches in `xusb.c`, notably fake USB3 companion assignment, Gen2 support, tracking completion polling, hardware tracking mode, idle tracking updates, and low-power configuration enablement.

## Risks

This header encodes object layout assumptions used by container casts. Any change to embedded base structures or typed wrappers can break callbacks across all SoC files.

Callback optionality is broad. Some SoCs omit sleepwalk, wake, LFPS, HSIC, or UTMI reset operations, so generic wrappers and callers must preserve fallback behavior.

The SoC descriptor is a shared contract. Incorrect port counts, pad lists, supply names, or feature flags can produce probe failures or subtle runtime misconfiguration even when source code compiles.

Register helper functions assume a valid mapped `padctl->regs` and use raw offsets supplied by SoC files. Bad offsets are not type-checked and can corrupt unrelated padctl state.

## Test And Build Signals

Build signals include all Tegra XUSB source files compiling against the same struct layouts, conditional SoC descriptor declarations matching enabled source exports, and no missing prototypes for shared helpers.

Runtime signals are indirect: successful generic padctl probe, correct dispatch from generic helpers to SoC callbacks, valid typed casts in lane/pad/port callbacks, and meaningful debug register traces from `padctl_readl()` and `padctl_writel()` when dynamic debug is enabled.
