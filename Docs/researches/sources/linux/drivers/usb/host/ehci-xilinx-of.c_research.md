# Research: sources/linux/drivers/usb/host/ehci-xilinx-of.c

## Purpose
`ehci-xilinx-of.c` provides Open Firmware platform glue for the Xilinx xps-usb-host EHCI core. It handles OF resource/IRQ mapping, enforces big-endian MMIO and descriptor mode, detects optional full-speed support, sets transaction-translator capability accordingly, and reports helpful warnings when unsupported low/full-speed devices cannot be enabled.

## Important APIs/Data Structures
- `ehci_xilinx_port_handed_over()` emits warnings when a port cannot be enabled, tailoring the message based on `hcd->has_tt`.
- `ehci_xilinx_of_hc_driver` is a direct `hc_driver` with standard EHCI callbacks and a custom `.port_handed_over`.
- `ehci_hcd_xilinx_of_probe()` maps OF address/IRQ resources, creates the HCD, sets endian flags, reads `"xlnx,support-usb-fs"`, sets `hcd->has_tt`, assigns `ehci->caps = hcd->regs + 0x100`, and adds the HCD.
- `ehci_hcd_xilinx_of_remove()` removes and releases the HCD.

## Control Flow
Probe rejects disabled USB, converts OF resource 0, creates an HCD, parses IRQ 0, maps MMIO, sets both `ehci->big_endian_mmio` and `ehci->big_endian_desc`, checks whether hardware supports full-speed devices, sets `hcd->has_tt` for FS support or clears it for HS-only builds, sets the capability base after the first debug/register region, and calls `usb_add_hcd()`. On failure it releases the HCD. Remove removes the HCD and releases it.

## Dependencies
The file depends on OF platform, address, and IRQ helpers; USB HCD and EHCI core callback symbols; big-endian EHCI support; and the Xilinx device-tree property `"xlnx,support-usb-fs"`.

## Integration Points
The driver binds compatible `"xlnx,xps-usb-host-1.00.a"` and platform driver name `"xilinx-of-ehci"`. It integrates with generic EHCI through a direct `hc_driver` and custom port handover behavior. Its `hcd->has_tt` setting controls whether the core can schedule full-speed traffic through an integrated transaction translator.

## Risks
The code unconditionally sets big-endian MMIO and descriptor flags, so build configuration and hardware must support that. Capability registers are assumed to start at MMIO + `0x100`. The full-speed property is read as an `int *` from raw OF property storage and expects value `1`; malformed property encoding can lead to HS-only behavior. `err_irq` also handles ioremap/add-HCD failures but does not explicitly dispose IRQ mappings, mirroring the older OF style.

## Test/Build Signals
Build signals include Xilinx OF platform, EHCI core, and big-endian EHCI descriptor/MMIO support. Runtime validation includes root hub enumeration on HS-only and FS-capable configurations, correct warnings when unsupported low/full-speed devices are attached, and successful device operation with capability registers at the expected offset.
