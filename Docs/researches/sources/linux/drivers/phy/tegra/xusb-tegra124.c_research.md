# Research: sources/linux/drivers/phy/tegra/xusb-tegra124.c

## Purpose

`xusb-tegra124.c` is the Tegra124/Tegra132 SoC implementation behind the generic Tegra XUSB pad controller. It describes Tegra124 lane capabilities, pad groups, port counts, regulator names, PHY operations, and SoC-specific register sequences for USB2 UTMI, ULPI, HSIC, PCIe, SATA, and USB3 SuperSpeed operation.

The file exports `tegra124_xusb_padctl_soc`, which `xusb.c` selects for `nvidia,tegra124-xusb-padctl` device-tree nodes. The generic core owns platform-driver probing and object registration; this file owns hardware programming and calibration for this SoC generation.

## Important APIs And Data Structures

`struct tegra124_xusb_fuse_calibration` stores USB2 pad calibration values read from `TEGRA_FUSE_SKU_CALIB_0`: per-pad high-speed current levels, high-speed IREF cap, termination range adjustment, and squelch level.

`struct tegra124_xusb_padctl` embeds `struct tegra_xusb_padctl` and adds the Tegra124 fuse calibration cache.

`tegra124_xusb_padctl_soc` is the exported SoC contract. It lists five pads (`usb2`, `ulpi`, `hsic`, `pcie`, `sata`), port ops and counts for three USB2 ports, one ULPI port, two HSIC ports, and two USB3 ports, plus global supplies `avdd-pll-utmip`, `avdd-pll-erefe`, `avdd-pex-pll`, and `hvdd-pex-pll-e`.

Lane descriptors are built with `TEGRA124_LANE()` and expose the legal `nvidia,function` strings for each pad family: USB2 uses `snps`, `xusb`, and `uart`; ULPI uses `snps` and `xusb`; HSIC is `snps` or `xusb`; PCIe/SATA lanes can serve PCIe, SATA, and USB3 SuperSpeed depending on lane.

The file defines `struct phy_ops` groups for each pad family and `struct tegra_xusb_lane_ops` probes/removes lane-private objects. Common helpers from `xusb.h` are used to cast base lane and pad objects to USB2, ULPI, HSIC, PCIe, or SATA specializations.

## Control Flow

Generic probe in `xusb.c` calls `tegra124_xusb_padctl_probe()`, which allocates `struct tegra124_xusb_padctl`, stores the base device and SoC pointer, then reads fuse calibration. The core later maps registers, enables supplies, creates pads, creates lanes under each pad, programs lane mux fields, creates ports, and enables ports.

USB2 PHY init/exit call `tegra124_xusb_padctl_enable()` and `tegra124_xusb_padctl_disable()`, reference-counting the AUX mux and XUSB padctl enable state. USB2 power-on programs fuse-derived squelch, disconnect, current, slew, IREF, and termination fields, sets the port capability to host, enables the per-port VBUS regulator, and powers the shared USB2 bias pad when the first USB2 lane is enabled. Power-off reverses the shared bias state when the last USB2 user exits and disables the regulator.

HSIC power-on configures pad trims and pull controls from lane properties, powers the HSIC pad, enables tracking, and waits for the tracking status where required. HSIC idle control is exposed through `tegra124_hsic_set_idle()`, allowing controller code to place a lane into or out of idle.

PCIe and SATA PHY power paths manage their respective PLLs, resets, IDDQ bits, and lock polling. The USB3 port enable path maps a USB3 port to a PCIe or SATA lane, programs `SS_PORT_MAP`, programs equalization and DFE defaults or saved context values, enables Q-eye, handles SATA PLL setup when the SuperSpeed lane uses SATA, and deasserts ELPG clamp/vcore bits. USB3 disable asserts clamps and marks the port disabled in the map.

`tegra124_usb3_save_context()` samples trained USB3 equalization fields from per-lane misc registers and stores them in the `tegra_xusb_usb3_port`, so a later enable can restore CTLE, DFE tap, and amplitude values.

## Dependencies

The implementation depends on the shared declarations and helpers in `xusb.h` and on the generic controller flow in `xusb.c`. It uses Linux PHY, regulator, reset, delay, I/O, device-tree, and module APIs.

Hardware dependencies include XUSB padctl registers, Tegra fuse reads via `tegra_fuse_readl()`, per-port VBUS regulators supplied by device tree, PCIe/SATA reset and PLL resources, and SoC-specific timing requirements around ELPG clamps, PLL lock, and tracking completion.

## Integration Points

`tegra124_xusb_padctl_soc` is compiled conditionally by the declarations in `xusb.h` and consumed by `xusb.c` through the OF match table. Pad, lane, PHY, and port objects created by the generic core dispatch back into this file through `tegra_xusb_pad_ops`, `tegra_xusb_lane_ops`, `phy_ops`, `tegra_xusb_port_ops`, and `tegra_xusb_padctl_ops`.

USB controller drivers can indirectly reach this file through exported generic helpers such as `tegra_xusb_padctl_usb3_save_context()` and `tegra_xusb_padctl_hsic_set_idle()`, which dispatch to Tegra124 implementations.

Device-tree integration is strict: enabled pad and lane nodes must use names matching the lane tables and valid `nvidia,function` strings, and USB3 port nodes must declare their USB2 companion so the generic parser can populate `struct tegra_xusb_usb3_port`.

## Risks

Register sequencing is timing-sensitive. PLL calibration, lock polling, ELPG clamp ordering, and bias-pad reference counting can break PHY bring-up or suspend/resume if reordered.

The USB3 lane map allows USB3 port 1 to map to either PCIe lane 1 or SATA lane 0 depending on mux function. Incorrect `nvidia,function` values or ambiguous enabled lanes can create conflicts or select the wrong SuperSpeed path.

USB2 calibration depends on fuse field interpretation and optional per-lane `hs_curr_level_offset`. Bad fuse reads or invalid offsets can produce marginal electrical behavior rather than obvious probe failures.

USB3 context save reads trained equalization data through debug/misc selector registers. If saved context is stale or sampled from the wrong lane family, subsequent restore can degrade SuperSpeed link training.

## Test And Build Signals

Build signals include successful compilation with `CONFIG_ARCH_TEGRA_124_SOC` or `CONFIG_ARCH_TEGRA_132_SOC`, resolution of the exported `tegra124_xusb_padctl_soc`, and no struct initializer drift against `xusb.h`.

Probe signals include successful fuse reads, all global supplies enabling, pad/lane registration from the `pads/lanes` hierarchy, and port registration from the `ports` hierarchy.

Runtime signals include USB2 VBUS regulator toggling, UTMI/ULPI/HSIC PHY power-on/off callbacks completing, PCIe/SATA PLL lock polling succeeding, USB3 ports mapping to the intended lanes, and `tegra_xusb_padctl_usb3_save_context()` returning success for active SuperSpeed ports.
