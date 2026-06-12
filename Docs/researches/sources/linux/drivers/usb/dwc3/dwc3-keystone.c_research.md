# Research: sources/linux/drivers/usb/dwc3/dwc3-keystone.c

## Purpose
`dwc3-keystone.c` is the TI Keystone/AM654 DWC3 glue layer. It powers an optional USB3 PHY, manages Keystone USBSS wrapper interrupts, enables runtime PM, and creates the child DWC3 core from device tree.

## Important APIs/data structures
`struct dwc3_keystone` stores the device, USBSS MMIO base, and optional USB3 PHY. `kdwc3_readl()` and `kdwc3_writel()` wrap MMIO access. `kdwc3_enable_irqs()` and `kdwc3_disable_irqs()` manipulate the wrapper core interrupt enable. `dwc3_keystone_interrupt()` clears wrapper interrupt status, re-enables the core interrupt, and writes EOI.

## Control flow
Probe allocates private state, maps the USBSS register block, gets the optional `usb3-phy`, resumes/resets/initializes/powers it, enables runtime PM, and skips wrapper IRQ setup for `ti,am654-dwc3`. Other variants request the shared wrapper IRQ and enable the DWC3 core interrupt. It then populates child devices from the parent node. Remove disables interrupts when applicable, unregisters child platform devices, releases runtime PM, powers off/exits the PHY, and drops PHY runtime PM.

## Dependencies
Depends on OF platform population, platform IRQ/resources, runtime PM, generic PHY APIs, MMIO accessors, and device-tree compatible matching.

## Integration points
Compatible strings are `ti,keystone-dwc3` and `ti,am654-dwc3`. The wrapper creates and removes the `snps,dwc3` child devices and handles the USBSS interrupt line around the child core IRQ path.

## Risks
AM654 intentionally skips wrapper IRQ processing, so compatible selection changes interrupt behavior. Error paths must unwind PHY power and runtime PM in the right order. `kdwc3_disable_irqs()` reads from the set register rather than a cached enable state, so future wrapper variants with different set/clear semantics could be fragile.

## Test/build signals
Build coverage needs PHY, runtime PM, OF, and DWC3 platform support. Runtime signals include successful PHY reset/init/power-on, child DWC3 probe, wrapper IRQ status clearing on Keystone, no IRQ setup on AM654, and clean remove with PHY power-off.
