# Research: sources/linux/drivers/usb/phy/phy-tegra-usb.c

## Purpose

This file implements the legacy `usb_phy` driver for NVIDIA Tegra USB PHY blocks. It supports UTMI, ULPI, and HSIC PHY modes, handles Tegra20 versus Tegra30+ register differences, sequences VBUS regulators and clocks, configures shared UTMI pads, and exposes suspend, shutdown, wakeup, and initialization callbacks to USB controller drivers through `struct usb_phy`.

## Important APIs/Data Structures

The platform driver is `tegra_usb_phy_driver`, matched by `nvidia,tegra20-usb-phy` and `nvidia,tegra30-usb-phy`. The externally visible object is `tegra_phy->u_phy`, registered with `usb_add_phy_dev()` and populated with `tegra_usb_phy_init()`, `tegra_usb_phy_shutdown()`, `tegra_usb_phy_set_wakeup()`, and `tegra_usb_phy_set_suspend()`.

Key data comes from `struct tegra_usb_phy` and `struct tegra_utmip_config` in the Tegra USB PHY headers. This file also defines `struct tegra_xtal_freq` and two SoC configuration tables, `tegra20_soc_config` and `tegra30_soc_config`, which select HostPC usage, USBMODE setup, UHSIC offsets, PMC AO power handling, and tuning requirements.

## Control Flow

Probe maps the shared controller/PHY register window, reads `dr_mode`, obtains the VBUS regulator and `pll_u` clock, optionally locates the PMC regmap, and branches by `of_usb_get_phy_mode()`. UTMI and HSIC modes read UTMI tuning properties and obtain the shared UTMI pad clock/reset. ULPI mode obtains the ULPI link clock, reset GPIO, creates an ULPI `usb_phy` with `devm_otg_ulpi_create()`, and points it at the ULPI viewport register.

Initialization enables `pll_u`, matches its parent frequency against `tegra_freq_table`, enables VBUS, opens UTMI pads when needed, configures PMC wake detectors, and powers on the selected PHY. UTMI power-on programs PLL timing, debounce, transceiver slew and squelch tuning, charger powerdown state, USB mode, wake detector state, and shared pad bias. ULPI power-on resets the external PHY, enables ULPI timing bypass/trimmers, and writes ULPI registers through the viewport helper. HSIC power-on programs HSIC pads, PLL, RX/TX timing, port speed selection, and waits for `USB_PHY_CLK_VALID`.

Suspend calls `tegra_usb_phy_power_off()` or `tegra_usb_phy_power_on()` while the shared controller IRQ is disabled. Shutdown disables wakeup, powers off the PHY, closes UTMI pads if applicable, disables VBUS and `pll_u`, and clears the selected frequency pointer.

## Dependencies

The file depends on platform devices, OF properties, clocks, resets, regulators, GPIO descriptors, regmap-backed PMC access, MMIO helpers, `readl_relaxed_poll_timeout()`, USB OTG/PHY definitions, and the generic legacy USB PHY registry implemented in `phy.c`. ULPI mode depends on the listed `phy-ulpi.c` and `phy-ulpi-viewport.c` helpers.

## Integration Points

USB controller drivers retrieve this PHY through the legacy `usb_phy` registry and invoke `init`, `shutdown`, `set_suspend`, and `set_wakeup`. Device tree provides the compatible string, memory resources, `phy_type`, `dr_mode`, tuning properties, clocks, resets, regulator, reset GPIO, IRQ, and optional `nvidia,pmc` phandle. Shared UTMI pad accounting is global across PHY instances via `utmip_pad_count`.

## Risks

The register window is shared with the USB controller, so suspend and wakeup reprogramming can race with controller interrupt handling if the shared IRQ is not disabled correctly. UTMI pad state is shared and reference-counted; imbalance can power down bias circuitry while another PHY still needs it. Missing or wrong DT tuning values produce hard probe failures. Wakeup support is only implemented for UTMI device/OTG paths; ULPI wakeup returns `-EOPNOTSUPP` if requested. The code relies on SoC flags to select register layouts, making incorrect compatibles risky.

## Test/Build Signals

Build coverage requires the Tegra USB PHY headers, legacy USB PHY core, regulator, reset, GPIO, clock, regmap, and ULPI helpers. Runtime signals include successful probe, `usb_add_phy_dev()` registration, valid `pll_u` parent rate, successful VBUS enable, stable `USB_PHY_CLK_VALID` polling, and absence of UTMI tuning-property errors. Hardware testing should cover UTMI, ULPI, HSIC, host/device/OTG modes, suspend/resume, wakeup IRQ handling, and multiple UTMI PHY users sharing the pad block.
