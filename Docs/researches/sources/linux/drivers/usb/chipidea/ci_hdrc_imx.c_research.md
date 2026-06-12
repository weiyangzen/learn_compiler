# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_imx.c

## Purpose
`ci_hdrc_imx.c` is the NXP/Freescale i.MX and S32G ChipIdea glue driver. It gathers SoC-specific flags, clock and wakeup resources, usbmisc companion data, PHYs, HSIC pinctrl/regulator setup, PM QoS, and then instantiates the generic `ci_hdrc` core device.

## Important APIs/Data Structures
`struct ci_hdrc_imx_platform_flag` stores per-compatible flags. `struct ci_hdrc_imx_data` stores PHY, core platform device, clocks, usbmisc data, wakeup IRQ, runtime PM state, pinctrl, HSIC regulator, three-clock mode, PM QoS request, and matched platform flags. The main APIs are platform-driver callbacks `ci_hdrc_imx_probe`, `ci_hdrc_imx_remove`, `ci_hdrc_imx_shutdown`, and PM callbacks.

## Control Flow
Probe matches the compatible table, creates platform data with default short-packet-limit flag and notify callback, parses usbmisc phandle and properties, handles HSIC-specific pinctrl/regulator setup, optionally adds PM QoS, enables clocks, obtains legacy USB PHY, optionally overrides PHY control for older ULPI platforms, requests wakeup IRQ, initializes usbmisc, creates the core child with `ci_hdrc_add_device`, records extcon/role-switch facts into usbmisc data, runs post-init, and enables runtime PM. Remove reverses runtime PM, child device, PHY, clocks, QoS, and usbmisc references.

## Dependencies
It depends on OF matching, clocks, regulators, pinctrl, runtime PM, USB PHY, USB OF helpers, PM QoS, `ci_hdrc_add_device`, `ci_hdrc_query_available_role`, and usbmisc functions declared in `ci_hdrc_imx.h`.

## Integration Points
The notify callback handles HSIC active/suspend events, charger detection on VBUS changes, and pullup events from the core/UDC. Wakeup IRQ resumes the child core device. The usbmisc companion receives role, ID, VBUS, PHY, over-current, power polarity, and tuning data.

## Risks
Clock and usbmisc lifetime ordering is complex; failures must unwind references and clocks precisely. The remove path checks `data->ci_pdev` before disabling clocks/QoS, so partial probe failures depend on that marker. Wakeup IRQ is requested with `IRQF_NO_AUTOEN` and must be enabled/disabled consistently during suspend/resume. HSIC pinctrl or regulator errors can block probe.

## Test/Build Signals
Build requires OF, USB ChipIdea, i.MX usbmisc symbols, and PM helpers. Runtime signals include successful child `ci_hdrc` probe, usbmisc init/post-init messages absent of errors, wakeup from runtime/system suspend, HSIC active/suspend notifications, and correct role availability reported to usbmisc.
