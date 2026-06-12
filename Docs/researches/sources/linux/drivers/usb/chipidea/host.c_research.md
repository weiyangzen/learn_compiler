# Research: sources/linux/drivers/usb/chipidea/host.c

## Purpose
`host.c` implements the ChipIdea host role by adapting the generic EHCI HCD to ChipIdea hardware and platform quirks.

## Important APIs/Data Structures
The role initializer is `ci_hdrc_host_init`; teardown helper is `ci_hdrc_host_destroy`; global EHCI setup is `ci_hdrc_host_driver_init`. `struct ehci_ci_priv` stores a VBUS regulator and enable state. `struct ci_hdrc_dma_aligned_buffer` tracks temporary aligned URB buffers. The file overrides EHCI port power, reset, hub control, bus suspend, and optional DMA map/unmap callbacks.

## Control Flow
`ci_hdrc_host_driver_init` initializes the EHCI driver template and replaces bus suspend and hub control. Starting the role creates an HCD, fills resource, TT, PHY, and EHCI fields from `struct ci_hdrc`, handles VBUS regulator policy, selects host pinctrl, stores `ci->hcd`, and calls `usb_add_hcd`. Stopping removes and releases the HCD, sends controller stopped notifications, disables early VBUS if needed, clears OTG host pointer, and restores default pinctrl.

## Dependencies
It depends on EHCI internals, USB HCD APIs, regulators, pinctrl, ChipIdea core helpers, platform data flags, and OTG FSM checks.

## Integration Points
`core.c` registers this role via `ci_hdrc_host_init` and delegates host IRQs through `host_irq`. OTG FSM mode sets `otg->host` and `otg_port`. Platform glue can provide `hub_control`, VBUS regulator, pinctrl states, and notify callbacks.

## Risks
The file mutates the global `ci_ehci_hc_driver` when aligned DMA is required; this affects all ChipIdea host instances after initialization. DMA alignment bounce buffers must copy back IN data correctly and clear `URB_ALIGNED_TEMP_BUFFER`. Hub control has careful locking and platform callback delegation. Early VBUS enable must be unwound on `usb_add_hcd` failure.

## Test/Build Signals
Build requires `CONFIG_USB_CHIPIDEA_HOST` and EHCI internals. Runtime signals include host enumeration, VBUS regulator toggling, HSIC high-speed forcing, suspend/resume without speed fallback, and successful operation with unaligned URB buffers when the platform flag is set.
