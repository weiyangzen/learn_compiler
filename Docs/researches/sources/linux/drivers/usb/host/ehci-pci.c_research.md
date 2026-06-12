# Research: sources/linux/drivers/usb/host/ehci-pci.c

## Purpose
`ehci-pci.c` is the PCI bus glue for generic EHCI USB 2.0 controllers. It binds PCI-class EHCI devices, applies vendor/device-specific quirks before and after `ehci_setup()`, handles PCI PM callbacks, and delegates most HCD lifecycle work to the generic USB PCI HCD framework.

## Important APIs/Data Structures
- `ehci_pci_setup()` is the reset override and quirk hub; it sets `ehci->caps = hcd->regs`, applies DMA, endian, TT, selective suspend, dummy-QH, PLL, frame-index, Synopsys, Aspeed, and Zhaoxin flags, discovers optional debug port, calls `ehci_setup()`, then applies post-setup fixes.
- `ehci_pci_reinit()` enables PCI MWI and applies Intel Quark threshold tuning.
- `bypass_pci_id_table` excludes EHCI-class devices owned by more specific ChipIdea drivers.
- `pci_overrides.reset = ehci_pci_setup` customizes the generic EHCI core.
- PCI callbacks use `usb_hcd_pci_probe()`, `usb_hcd_pci_remove()`, `usb_hcd_pci_shutdown()`, and `usb_hcd_pci_pm_ops`.

## Control Flow
Module init initializes the EHCI HCD driver, assigns special PCI suspend/resume callbacks into the HCD driver, and registers `ehci_pci_driver`. PCI probe skips bypassed IDs and delegates to `usb_hcd_pci_probe()`, which eventually invokes `ehci_pci_setup()`. Setup applies pre-reset quirks, calls `ehci_setup()`, applies post-reset quirks, repairs bad companion/port counts for some devices, reads SBRN when valid, checks legacy PCI wakeup capability, warns for selective suspend limitations, and reinitializes PCI features. Remove clears MWI and delegates removal.

## Dependencies
This file depends on PCI core IDs/config access, USB HCD PCI helpers, EHCI core APIs, and `pci-quirks.h` functions such as AMD PLL/hang checks. Conditional PM support supplies `ehci_pci_resume()` and maps `ehci_suspend` into PCI suspend.

## Integration Points
The PCI ID table matches any `PCI_CLASS_SERIAL_USB_EHCI` controller plus the STMicro ConneXT host. It integrates deeply with shared EHCI state by setting quirk bits in `struct ehci_hcd`, including `no_selective_suspend`, `amd_pll_fix`, `use_dummy_qh`, `frame_index_bug`, `has_synopsys_hc_bug`, `is_aspeed`, and `zx_wakeup_clear_needed`. Debug-port discovery populates `ehci->debug` when the PCI debug capability reports an enabled port.

## Risks
Vendor quirks are order-sensitive: some must run before DMA memory allocation in `ehci_setup()`, while others depend on initialized EHCI registers. Incorrect PCI IDs can either hide a controller from this driver or apply an unsafe quirk. Some devices lack SBRN registers and are skipped explicitly. The dummy-QH workaround changes periodic-list termination expectations for AMD/ATI hardware and must remain consistent with scheduler unlink code.

## Test/Build Signals
Build signals include PCI, EHCI HCD, and PCI quirks. Runtime signals include successful binding to EHCI-class PCI functions, no accidental binding to bypassed ChipIdea devices, correct quirk logs for known AMD/NVIDIA/ASPEED/Synopsys/MosChip hardware, successful suspend/resume including hibernation restore, and no DMA failures on systems requiring the NVIDIA 31-bit coherent mask.
