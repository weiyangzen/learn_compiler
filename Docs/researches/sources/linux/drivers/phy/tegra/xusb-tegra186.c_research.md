# Research: sources/linux/drivers/phy/tegra/xusb-tegra186.c

## Purpose

`xusb-tegra186.c` implements the Tegra186-family XUSB pad controller hardware layer. Despite the filename, it also contains the shared implementation and SoC tables for Tegra194 and Tegra234 variants. It supplies UTMI USB2 and USB3 lane handling, wake and sleepwalk support through always-on registers, UTMI pad power control, fuse calibration, context save/restore, and exported SoC descriptors.

The generic driver in `xusb.c` selects this implementation for `nvidia,tegra186-xusb-padctl`, `nvidia,tegra194-xusb-padctl`, and `nvidia,tegra234-xusb-padctl` when the corresponding SoC config is enabled.

## Important APIs And Data Structures

`struct tegra_xusb_fuse_calibration` stores dynamically allocated per-USB2-lane current calibration plus squelch, termination, and RPD control values read from Tegra fuses.

`struct tegra186_xusb_padctl` embeds the generic `tegra_xusb_padctl`, maps the AO register window as `ao_regs`, stores fuse calibration, owns the USB2 tracking clock, tracks enabled UTMI pads in a bitmap, and caches a small register context for suspend/resume.

`tegra186_xusb_padctl_ops` provides SoC callbacks for probe/remove, noirq suspend/resume, VBUS override, and UTMI bias pad power on/down. Lane callbacks add USB2 and USB3 sleepwalk, wake interrupt, and remote wake detection operations.

`tegra186_xusb_padctl_soc`, `tegra194_xusb_padctl_soc`, and `tegra234_xusb_padctl_soc` are exported SoC descriptors. Tegra186 exposes three USB2 and three USB3 ports plus a TODO-disabled HSIC block. Tegra194 and Tegra234 expose four USB2 and four USB3 ports, support Gen2, and set additional tracking and low-power capability flags.

## Control Flow

SoC probe allocates `struct tegra186_xusb_padctl`, maps the named `"ao"` memory resource, and reads fuse calibration. Generic probe then maps the main padctl register block, gets global supplies, resets the controller, creates pads/lanes, and creates ports.

USB2 lane probing parses `nvidia,function`; on this generation the USB2 lane tables effectively describe fixed XUSB-capable lanes. UTMI PHY init configures tracking and pad defaults. Power-on programs current level, termination, RPD control, squelch/disconnect levels, port capability, and VBUS regulator state, then marks the lane enabled in the bitmap and powers the shared UTMI bias pad as needed. Power-off clears the bitmap entry, disables VBUS, and powers down shared bias when no UTMI pads remain active.

USB2 sleepwalk enable programs AO registers: it disables existing sleepwalk state, sets debounce, clears fake events, selects the saved USB speed, configures the four sleepwalk phases, captures pad configuration, switches pad electrical control to XUSB_AO, sets wake trigger values, and enables wake detection. Disable reverses wake detection and returns pad control to XUSB vcore logic.

Wake enable and disable for USB2 and USB3 manipulate `XUSB_PADCTL_ELPG_PROGRAM` wake event and interrupt-enable bits. Remote wake detection checks whether the relevant wake interrupt enable and wake event bits are both set.

USB3 lane and PHY operations program SuperSpeed port capabilities, per-port speed capability when Gen2 is disabled, LFPS/wake-related state, and electrical controls. The USB3 port map is one-to-one by port index in this file.

Suspend saves `USB2_VBUS_ID`, `USB2_PAD_MUX`, `USB2_PORT_CAP`, and `SS_PORT_CAP`; resume restores them. Tegra194/Tegra234 use the same mechanics with wider lane/port tables and feature flags that alter tracking and low-power behavior.

## Dependencies

This file depends on the generic structures and dispatch points in `xusb.h` and `xusb.c`, Linux PHY and regulator APIs, clock APIs for USB2 tracking, device-tree resource lookup for the AO register range, MMIO accessors, delays, and Tegra fuse APIs.

The AO register window is mandatory for sleepwalk and wake configuration. Fuse data and per-port VBUS supplies are required for calibrated UTMI operation. Tegra194/Tegra234 behavior depends on SoC flags in `struct tegra_xusb_padctl_soc`, such as `supports_gen2`, `poll_trk_completed`, `trk_update_on_idle`, and `supports_lp_cfg_en`.

## Integration Points

The exported SoC descriptors are consumed by the OF match table in `xusb.c`. The generic pad/port setup calls this file's pad probes, lane probes, port mapping, PHY ops, and padctl ops.

USB controller and power-management code can reach the wake/sleepwalk functions through generic exported wrappers: `tegra_xusb_padctl_enable_phy_sleepwalk()`, `tegra_xusb_padctl_disable_phy_sleepwalk()`, `tegra_xusb_padctl_enable_phy_wake()`, `tegra_xusb_padctl_disable_phy_wake()`, and `tegra_xusb_padctl_remote_wake_detected()`.

The UTMI pad power hooks are exposed through `tegra_phy_xusb_utmi_pad_power_on()` and `tegra_phy_xusb_utmi_pad_power_down()`, which dispatch through `tegra186_xusb_padctl_ops`.

## Risks

Sleepwalk programming is stateful and order-sensitive. AO ownership bits, saved speed state, fake event masks, wake trigger values, and pad detector power state must remain consistent or remote wake can either fail or spuriously trigger.

The shared UTMI bias pad is protected by a bitmap, not by per-PHY object lifetime alone. Missing power-off calls or mismatched bitmap updates can leave tracking clocks and bias circuitry enabled or prematurely powered down.

Tegra186, Tegra194, and Tegra234 share code but differ in lane counts and feature flags. A change for one SoC can silently affect the others, especially around tracking mode and low-power configuration.

The HSIC path is partially present but disabled in Tegra186 SoC tables with TODO blocks. Enabling it would require more than adding port counts; lane tables, pad ops, and hardware validation would need review.

## Test And Build Signals

Build signals include successful compilation for the selected `CONFIG_ARCH_TEGRA_186_SOC`, `CONFIG_ARCH_TEGRA_194_SOC`, or `CONFIG_ARCH_TEGRA_234_SOC` settings and successful export of the relevant SoC descriptor.

Probe signals include the named `ao` resource mapping, fuse calibration reads, USB2 tracking clock lookup where used, global supply enablement, and creation of the expected USB2/USB3 pads and ports for the selected SoC.

Runtime signals include UTMI PHY power-on programming calibrated pad registers, VBUS override working for device/OTG modes, sleepwalk enable/disable completing without stuck wake events, remote wake detection matching hardware wake activity, and suspend/resume restoring port capability and VBUS/ID state.
