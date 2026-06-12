# Research: sources/linux/drivers/usb/dwc3/host.c

## Purpose
This file implements DWC3 host-mode glue by creating and configuring an `xhci-hcd` platform device backed by DWC3 resources. It also applies DWC3-specific xHCI platform properties, forwards wakeup settings, handles host IRQ resource naming, and powers off root-hub ports early to avoid VBUS glitches on some platforms.

## Important APIs/Data Structures
- Public lifecycle functions: `dwc3_host_init()` and `dwc3_host_exit()`.
- `dwc3_power_off_all_roothub_ports()` temporarily maps xHCI registers and clears `PORT_POWER` on all root hub ports.
- `dwc3_host_get_irq()` and `dwc3_host_fill_xhci_irq_res()` resolve host IRQ resources from named or fallback platform IRQs.
- `dwc3_xhci_plat_start()` is passed via `struct xhci_plat_priv` and enables SUSPHY when the primary xHCI HCD starts.
- `dwc3_xhci_plat_quirk` carries the platform-start callback to xHCI.

## Control Flow
`dwc3_host_init()` first powers off root-hub ports, resolves an IRQ, allocates an `xhci-hcd` platform device, adds DWC3 xHCI memory/IRQ resources, attaches software-node properties for quirks and capabilities, adds the DWC3 xHCI platform-private callback, registers the platform device, and propagates system wakeup state. `dwc3_host_exit()` clears wakeup setup for the child, re-enables SUSPHY, unregisters the xHCI platform device, and clears `dwc->xhci`.

## Dependencies
The implementation depends on Linux platform devices, IRQ trigger helpers, OF device nodes, USB HCD APIs, xHCI host headers, and DWC3 core state/resources. It directly uses xHCI operational register layout for root-hub port power manipulation.

## Integration Points
- Integrates DWC3 core role management with the generic xHCI platform driver through a child platform device.
- Passes xHCI quirks such as scatter-gather TRB cache size, write-64 order, USB2/USB3 LPM properties, broken port disable, and interrupter count.
- Shares `dwc->xhci_resources` prepared by core probing and exported lifecycle calls declared in `glue.h`.

## Risks
- Temporary MMIO mapping of xHCI registers assumes the resource range and `DWC3_XHCI_REGS_END` cover needed capability/port registers.
- IRQ fallback order must match platform descriptions; a wrong IRQ resource breaks host interrupts.
- Software-node property ordering uses a fixed-size array, so adding properties must preserve capacity.
- Root-hub power manipulation is platform-sensitive and can affect VBUS behavior before the xHCI driver fully owns the device.

## Test/Build Signals
- Build requires xHCI platform support and DWC3 host mode symbols.
- Runtime signals include creation of the `xhci-hcd` platform child, successful xHCI probe, working host enumeration, correct wakeup behavior, and clean unregister on role switch or driver removal.
