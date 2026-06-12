# Research: sources/linux/drivers/usb/host/ehci-ppc-of.c

## Purpose
`ehci-ppc-of.c` provides Open Firmware platform glue for PowerPC on-chip EHCI controllers, notably AMCC/PPC 440EPx. It defines a direct `hc_driver`, maps OF resources/IRQs, configures big-endian register/descriptor modes, applies a 440EPx Break Memory Transfer erratum workaround, and coordinates an AMCC USB2/USB3 OHCI companion erratum.

## Important APIs/Data Structures
- `ehci_ppc_of_hc_driver` is a full static `hc_driver` mapping EHCI core callbacks directly.
- `ppc44x_enable_bmt()` maps the second register resource and writes `PPC440EPX_EHCI0_INSREG_BMT` to INSNREG3.
- `ehci_hcd_ppc_of_probe()` handles OF resource conversion, IRQ mapping, MMIO mapping, OHCI companion detection, endian properties, capability assignment, BMT setup, and `usb_add_hcd()`.
- `ehci_hcd_ppc_of_remove()` removes the HCD, disposes IRQ mapping, and may call `set_ohci_hcfs()` to keep the OHCI core operational.

## Control Flow
Probe rejects disabled USB, converts OF address resource 0, creates an HCD with the local `hc_driver`, maps IRQ 0, ioremaps MMIO, checks for `"ibm,usb-ohci-440epx"` companion state, maps the OHCI HC control register when available, sets endian flags from OF properties, sets `ehci->caps = hcd->regs`, applies BMT for `"ibm,usb-ehci-440epx"`, adds the HCD, and enables wakeup. Remove removes the HCD, releases IRQ mapping, tests for the OHCI companion region, optionally forces OHCI operational state via `set_ohci_hcfs()`, and releases the HCD.

## Dependencies
The file depends on OF address/IRQ/platform APIs, USB HCD and EHCI core callback symbols, PowerPC big-endian I/O helpers, and `set_ohci_hcfs()`/AMCC quirk state from `ehci.h`.

## Integration Points
The driver binds OF nodes compatible with `"usb-ehci"` under the platform driver name `"ppc-of-ehci"`. It integrates with EHCI by directly declaring all HCD callbacks rather than using `ehci_init_driver()`. It integrates with an OHCI companion controller through device tree compatible lookup and shared OHCI control-register state for the AMCC USB23 erratum.

## Risks
Endian properties must match hardware; incorrect `big-endian`, `big-endian-regs`, or `big-endian-desc` values can break MMIO or DMA descriptors. IRQ parse failure maps to `-EBUSY`. The OHCI companion coordination depends on probing memory-region ownership and can be sensitive to driver load order. `ppc44x_enable_bmt()` maps resource index 1 and writes a fixed register index, so the OF resource layout must be correct.

## Test/Build Signals
Build signals include PowerPC OF platform, EHCI core, and big-endian MMIO/descriptor support when required. Runtime validation includes successful IRQ mapping, BMT debug status on 440EPx, correct OHCI companion behavior during EHCI remove, root hub enumeration, and no endian-related descriptor faults under USB traffic.
