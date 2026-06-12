# Research: sources/linux/drivers/usb/host/ohci-at91.c

## Purpose

`ohci-at91.c` is the Atmel/Microchip AT91 platform glue driver for the generic OHCI USB host controller core. It allocates and registers an OHCI HCD, manages AT91-specific clocks, configures per-port VBUS and overcurrent GPIOs from device tree, overrides root-hub operations to expose board-specific power and overcurrent behavior, and handles suspend/resume quirks for AT91 slow-clock and SFR/SMC controlled USB suspend.

## Important APIs and Data Structures

- `struct at91_usbh_data` is per-device platform data allocated during probe. It stores up to three VBUS GPIOs, overcurrent GPIOs, port count, overcurrent support, current overcurrent status, and overcurrent change flags.
- `struct ohci_at91_priv` is OHCI private data allocated through `ohci_driver_overrides.extra_priv_size`. It stores `iclk`, `fclk`, `hclk`, clock state, saved wakeup mode, optional SFR regmap, and optional secure monitor call ID for suspend control.
- `ohci_at91_hc_driver` is initialized by `ohci_init_driver()` and then has `.hub_status_data` and `.hub_control` overridden.
- `at91_start_clock()` and `at91_stop_clock()` manage the interface, function, and AHB clocks. The function clock is set to 48 MHz before enable.
- `ohci_at91_hub_control()` handles USB root-hub requests that need AT91-specific behavior: port power GPIO, overcurrent flags, hub descriptor power/overcurrent characteristics, and port suspend programming.
- `ohci_at91_port_suspend()` controls platform suspend either through an ARM SMCCC call from `microchip,suspend-smc-id` or through an SFR regmap found by compatible string.

## Control Flow

Driver initialization in `ohci_at91_init()` checks `usb_disabled()`, initializes `ohci_at91_hc_driver` with extra private storage, overrides root-hub callbacks, and registers the platform driver.

Platform probe starts at `ohci_hcd_at91_drv_probe()`. It coerces a 32-bit DMA mask, allocates `at91_usbh_data`, stores it as `platform_data`, reads `num-ports`, obtains indexed `atmel,vbus` GPIOs as outputs, obtains indexed `atmel,oc` GPIOs as inputs, requests overcurrent IRQs when present, enables device wakeup, then calls `usb_hcd_at91_probe()`.

`usb_hcd_at91_probe()` obtains the platform IRQ, allocates an HCD, maps the register resource, gets `ohci_clk`, `uhpck`, and `hclk`, locates the SFR suspend path, sets `ohci->num_ports`, starts clocks/controller reset with `at91_start_hc()`, seeds `ohci->hc_control` with `OHCI_CTRL_RWC`, and registers the HCD with `usb_add_hcd()`.

Root-hub status and control flow are partially delegated to generic OHCI. `ohci_at91_hub_status_data()` calls `ohci_hub_status_data()` and ORs in port-change bits when AT91 overcurrent change flags are set. `ohci_at91_hub_control()` handles set/clear power, set/clear suspend, clear overcurrent change/status, modifies hub descriptor characteristics, and patches `GetPortStatus` with VBUS and overcurrent state. Other requests pass through `ohci_hub_control()`.

Overcurrent IRQs enter `ohci_hcd_at91_overcurrent_irq()`. The handler finds the port associated with the IRQ GPIO, reads the GPIO value, disables VBUS on active overcurrent assertion, and marks status/change bits for root-hub reporting.

Suspend flow in `ohci_hcd_at91_drv_suspend()` decides whether wakeup can remain enabled, enables IRQ wake when appropriate, calls `ohci_suspend()`, and either stops clocks after placing the root hub in halted state or leaves clocks active for wakeup. Resume clears platform USB suspend, disables IRQ wake or restarts clocks, then calls `ohci_resume()` with the hibernated flag set when clocks were stopped.

Remove disables port power, disables wakeup, removes the HCD, stops clocks, and releases the HCD.

## Dependencies

This file depends on the generic OHCI core through `ohci.h`, `ohci_init_driver()`, `ohci_setup` indirectly through the initialized driver, `ohci_hub_control()`, `ohci_hub_status_data()`, `ohci_suspend()`, and `ohci_resume()`. It also depends on Linux platform, clock, GPIO descriptor, IRQ, DMA, OF, regmap/syscon, MFD SFR, ARM SMCCC, USB HCD, and AT91 SoC headers.

Device-tree inputs include `compatible = "atmel,at91rm9200-ohci"`, `num-ports`, indexed `atmel,vbus` GPIOs, indexed `atmel,oc` GPIOs, and optional `microchip,suspend-smc-id`. SFR lookup is by compatible strings `atmel,sama5d2-sfr` or `microchip,sam9x60-sfr`.

## Integration Points

- Platform driver name is `at91_ohci`; module alias is `platform:at91_ohci`.
- It integrates with the generic OHCI HCD by customizing the `hc_driver` after `ohci_init_driver()`.
- It uses `pdev->dev.platform_data` internally as a container for parsed device-tree GPIO data.
- It integrates with Linux wakeup policy through `device_init_wakeup()`, `device_wakeup_enable()`, `device_may_wakeup()`, and IRQ wake.
- It integrates with board power circuitry through GPIO-controlled VBUS and overcurrent inputs.
- It integrates with AT91 low-power hardware through either secure monitor calls or SFR regmap writes to `AT91_SFR_OHCIICR`.

## Risks

- `pdata->ports` is set only if `num-ports` exists. If the property is absent, the default zero port count can prevent GPIO setup and set `ohci->num_ports` to zero.
- VBUS GPIO pointers are passed to `gpiod_set_value()` and `gpiod_get_value()` after only port-index validation. Optional missing GPIOs must be safe for the gpiod helpers in the target kernel.
- Overcurrent IRQ handling treats low GPIO value as asserted overcurrent; board polarity must match the descriptor configuration.
- Root-hub request handling decrements `wIndex` before validation, so all direct AT91 paths depend on one-based USB port numbers becoming zero-based array indexes.
- Suspend behavior intentionally resets/discards connection state when clocks stop. This is correct for the documented hardware limitation but can affect device persistence across low-power transitions.
- SFR suspend failures are mostly ignored from hub-control suspend paths, so a failed platform suspend request may not propagate to USB callers.

## Test and Build Signals

- Build signals: compile with AT91, GPIO descriptor, regmap/syscon, ARM SMCCC, and OHCI core support; `ohci_at91_hc_driver` must link against generic OHCI symbols.
- Probe signals: successful 32-bit DMA mask coercion, clock acquisition for `ohci_clk`, `uhpck`, and `hclk`, resource mapping, IRQ acquisition, and `usb_add_hcd()` success.
- Runtime signals: root hub reports the configured number of ports, `SetPortFeature(POWER)` toggles VBUS GPIOs, overcurrent IRQs clear VBUS and surface `C_OVER_CURRENT`, and hub descriptors report individual port power switching and overcurrent when supported.
- PM signals: suspend/resume should not hang, wake-capable suspend should leave wake IRQ enabled only while needed, and non-wakeup suspend should restart clocks and reset through `ohci_resume(..., hibernated = true)`.
