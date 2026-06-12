# Research: sources/linux/drivers/usb/chipidea/ci_hdrc_msm.c

## Purpose
`ci_hdrc_msm.c` is the Qualcomm MSM ChipIdea glue driver. It prepares clocks, resets, PHY muxing, a POR reset controller, Qualcomm-specific PHY register fixes, and then creates the generic `ci_hdrc` child.

## Important APIs/Data Structures
`struct ci_hdrc_msm` stores the child platform device, core/interface/full-speed clocks, embedded platform data, reset controller device, secondary PHY/HSIC flags, and vendor register base. Key callbacks are `ci_hdrc_msm_probe`, `ci_hdrc_msm_remove`, `ci_hdrc_msm_notify_event`, `ci_hdrc_msm_por_reset`, and `ci_hdrc_msm_mux_phy`.

## Control Flow
Probe initializes platform data with shared-register, disabled-streaming, AHB-burst override, and override-PHY-control flags. It obtains reset and clocks, maps vendor registers, registers a two-line reset controller, toggles the core reset with clocks, enables core/interface clocks, optionally selects a PHY through a syscon phandle, detects HSIC child PHY, and calls `ci_hdrc_add_device`. The notify callback handles core reset events by configuring PHY mode, powering PHY, setting AHB mode, applying PHY workarounds, and enabling session-valid control when external VBUS/role switch is used; it powers PHY off on controller stopped.

## Dependencies
Dependencies include clocks, reset framework, reset-controller provider API, syscon/regmap, OF, extcon awareness through platform data, PHY APIs, and generic ChipIdea core functions and register helpers.

## Integration Points
The embedded reset controller gives PHY consumers access to primary/secondary POR reset. `notify_event` is invoked by the generic core during controller reset and stop. The child `ci_hdrc` core receives the same platform resources and uses the MSM platform data.

## Risks
PHY ownership is intentionally overridden by glue; missing notify events can leave the PHY uninitialized. Vendor register offsets are hard-coded relative to the mapped secondary resource. Probe error paths must disable clocks in reverse order. The optional `phy-select` syscon can silently be absent, but malformed phandles or regmap writes fail probe.

## Test/Build Signals
Build requires Qualcomm OF platform, reset, regmap/syscon, PHY, and ChipIdea core symbols. Runtime signals include child probe success, reset controller registration, no PHY power-on errors at controller reset, and correct behavior with ULPI versus HSIC PHY nodes.
