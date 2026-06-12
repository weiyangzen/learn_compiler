# Research: sources/linux/drivers/usb/host/ehci-st.c

## Purpose
`ehci-st.c` is the STMicroelectronics EHCI platform driver for `"st,st-ehci-300x"` controllers. It extends generic EHCI setup with ST packet-buffer threshold programming, multiple clocks including optional 48 MHz clock rate setup, power and soft reset controls, generic PHY initialization/power, pinctrl sleep/default transitions, and suspend/resume power sequencing.

## Important APIs/Data Structures
- `struct st_ehci_platform_priv` stores up to three clocks, optional `clk48`, power and softreset reset controls, and a generic PHY.
- `st_ehci_platform_reset()` writes `AHB2STBUS_INSREG01` to set IN/OUT packet buffer thresholds to 128 bytes, sets the capability offset, and calls `ehci_setup()`.
- `st_ehci_platform_power_on()` deasserts power/reset controls, sets `clk48` to 48 MHz if present, enables clocks, initializes the PHY, and powers it on.
- `st_ehci_platform_power_off()` asserts resets, powers off/exits PHY, and disables clocks.
- `st_ehci_platform_probe()` acquires resources and registers the HCD; PM callbacks wrap EHCI suspend/resume with power and pinctrl state changes.

## Control Flow
Probe creates an HCD, stores default pdata, gets the `"usb"` PHY, enumerates OF clocks, optionally gets `"clk48"`, gets shared `"power"` and `"softreset"` reset controls, powers on the hardware, maps MMIO, records resource bounds, adds the HCD, enables wakeup, and stores drvdata. Remove removes the HCD, powers off, drops clock references, releases HCD, and clears default pdata. Suspend calls `ehci_suspend()`, powers down through pdata, and selects pinctrl sleep state. Resume selects default pinctrl state, powers on, then calls `ehci_resume(hcd, false)`.

## Dependencies
The file depends on clock, reset, generic PHY, platform resource, OF, pinctrl, USB HCD, `usb_ehci_pdata`, and EHCI core helpers. It uses the common EHCI driver initialization mechanism with `platform_overrides`.

## Integration Points
The driver binds `"st,st-ehci-300x"` and platform driver name `"st-ehci"`. EHCI private data holds ST power resources through `extra_priv_size`. The reset override uses pdata `caps_offset` and writes an ST-specific AHB2STBUS register before generic EHCI setup. PM integrates with `SIMPLE_DEV_PM_OPS` under `CONFIG_PM_SLEEP`.

## Risks
Power-off asserts resets before powering off/exiting the PHY, so reset providers and PHY providers must tolerate that ordering. Probe error handling after `power_on()` jumps to clock-put/HCD cleanup without explicitly calling `power_off()`, which may leave enabled resources if later MMIO map or `usb_add_hcd()` fails. Optional reset controls are allowed to be NULL through devm helpers, so reset sequencing depends on provider presence. Threshold register offset assumes a specific ST register layout.

## Test/Build Signals
Build signals include ST platform support, PHY, reset, pinctrl, clocks, and EHCI core. Runtime validation should cover clock acquisition including optional `clk48`, reset deassert/assert, PHY init/power-on/off, successful root hub enumeration, suspend/resume with pinctrl state transitions, and failure-injection around MMIO mapping or `usb_add_hcd()` to verify resource unwind.
