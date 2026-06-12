# Research: sources/linux/drivers/usb/host/uhci-pci.c

## Purpose
`uhci-pci.c` is the PCI bus glue for the common UHCI HCD. It binds PCI UHCI class devices, handles PCI-specific legacy/wakeup configuration, installs vendor quirk callbacks, wraps PCI HCD probe/remove/PM operations, and defines the PCI-specific `hc_driver`.

## Important APIs and Data Structures
- `uhci_pci_reset_hc()` and `uhci_pci_check_and_reset_hc()` call shared PCI USB legacy quirk helpers from `pci-quirks.h`.
- `uhci_pci_configure_hc()` programs USB legacy support and disables Intel non-PME wakeup when running.
- `uhci_pci_resume_detect_interrupts_are_broken()` handles Genesys and Intel overcurrent/resume-detect quirks.
- `uhci_pci_global_suspend_mode_is_broken()` handles the Asus A7V8X DMI wakeup quirk.
- `uhci_pci_init()` initializes PCI I/O base, port count, overcurrent polarity, HP reset-delay quirk, wakeup capability, and common callback pointers.
- `uhci_driver` is the PCI `struct hc_driver`.
- `uhci_pci_driver` is the `struct pci_driver` matching UHCI class devices.

## Control Flow
PCI probe delegates to `usb_hcd_pci_probe()` with `uhci_driver`; usbcore calls `uhci_pci_init()` as the reset callback. Initialization stores the I/O base from the HCD resource, counts ports, applies vendor quirks, sets function pointers in `struct uhci_hcd`, kicks BIOS/firmware off the controller, and resets if needed. Suspend disables PIRQ at `USBLEGSUP`, optionally enables Intel non-PME wakeup, clears hardware accessibility, synchronizes IRQ, and handles pending wake races. Resume marks hardware accessible, resets after hibernation or checks firmware-changed state, reconfigures registers, reports lost root-hub power if reset, and polls root hub status.

## Dependencies
The file depends on PCI class matching, usbcore PCI HCD helpers, `pci-quirks.h`, DMI, UHCI common state and callbacks, and I/O-port register access. It is included into `uhci-hcd.c` when PCI USB and I/O-port support are configured.

## Integration Points
The PCI driver is registered by `uhci_hcd_init()` through the `PCI_DRIVER` macro. Its `hc_driver` installs common UHCI URB, hub, IRQ, frame, endpoint, start, and stop callbacks. It also provides PCI-specific PM callbacks through `usb_hcd_pci_pm_ops`. `MODULE_SOFTDEP("pre: ehci_pci")` influences module loading order relative to EHCI PCI.

## Risks
The code assumes UHCI PCI registers are in I/O space. Vendor quirk correctness affects overcurrent reporting, resume-detect interrupts, HP port reset timing, and system wake behavior. Suspend/resume races with wakeup are explicitly handled but depend on `HCD_WAKEUP_PENDING()` and root-hub polling. Shutdown intentionally avoids locking because it may run in damaged-kernel or kexec scenarios.

## Test and Build Signals
Build requires PCI, I/O ports, and UHCI core support. Runtime signals include PCI class binding, successful `usb_hcd_pci_probe()`, correct port detection, no BIOS legacy ownership conflicts, working suspend/resume and wakeup behavior, and clean kexec/shutdown quiescence.
