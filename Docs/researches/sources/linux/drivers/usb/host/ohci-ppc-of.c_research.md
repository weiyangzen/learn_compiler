# Research: sources/linux/drivers/usb/host/ohci-ppc-of.c

## Purpose
`ohci-ppc-of.c` is Open Firmware platform glue for PowerPC OHCI controllers. It predates the generic platform driver style and defines its own `hc_driver` using shared OHCI internals, with special handling for big-endian controllers and a 440EPx EHCI interaction erratum.

## Important APIs/data structures
- Defines `ohci_ppc_of_hc_driver` with shared OHCI callbacks but custom `.start`.
- `ohci_ppc_of_start()` calls `ohci_init()` and `ohci_run()` directly.
- OF match table supports big-endian compatibles `"ohci-bigendian"`/`"ohci-be"` and little-endian `"ohci-le"` depending on Kconfig.
- Big-endian devices set `OHCI_QUIRK_BE_MMIO`, `OHCI_QUIRK_BE_DESC`, and sometimes `OHCI_QUIRK_FRAME_NO`.

## Control flow
Probe checks whether USB is disabled, determines endianness from compatible strings, converts OF address to resource, creates the HCD, maps registers, maps the IRQ, sets OHCI endian flags, initializes HCD state, and calls `usb_add_hcd()`. On add failure, it checks for an IBM 440EPx EHCI node and may suspend the OHCI controller if EHCI owns a related resource. Remove removes the HCD, disposes IRQ mapping, and releases the HCD.

## Dependencies
Depends on OF address/IRQ helpers, platform driver core, PowerPC endian Kconfig selections, shared OHCI internals included by `ohci-hcd.c`, and USB HCD core.

## Integration points
This file is conditionally included into `ohci-hcd.c` rather than built as a normal standalone module in this source layout. It uses shared static functions such as `ohci_init()`, `ohci_run()`, `ohci_stop()`, and `ohci_irq()` from the including translation unit.

## Risks
The compile-time `#error` requires at least one PPC-OF endian mode. Big-endian flag setup must match Kconfig and hardware. The 440EPx erratum handling is unusual because it runs after `usb_add_hcd()` failure and uses resource probing of an EHCI node to decide whether to suspend OHCI.

## Test/build signals
Build with `CONFIG_USB_OHCI_HCD_PPC_OF_BE` and/or `_LE`. Runtime signals include correct OF address/IRQ mapping, endian-correct register access, successful enumeration on BE and LE controllers, clean IRQ disposal on remove, and no regression around 440EPx EHCI/OHCI coexistence.
