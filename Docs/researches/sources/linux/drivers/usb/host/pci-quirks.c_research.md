# Research: sources/linux/drivers/usb/host/pci-quirks.c

## Purpose
`pci-quirks.c` contains PCI-specific USB host-controller workaround code. It handles early BIOS/OS handoff for UHCI, OHCI, EHCI, and xHCI controllers; exports AMD chipset quirks used by USB host drivers; applies an ASMedia flow-control workaround; and switches Intel shared EHCI/xHCI ports to the desired owner.

The file is designed to run both as callable helper code and as a PCI fixup through `DECLARE_PCI_FIXUP_CLASS_FINAL()`, so some paths execute before normal USB driver probing.

## Important APIs/Data Structures
- `enum amd_chipset_gen`, `struct amd_chipset_type`, and global `amd_chipset` record AMD southbridge/northbridge identification, reference counts, isochronous quirk users, and whether the PLL quirk is needed.
- `amd_lock` serializes global AMD quirk state, including reference counting and PLL enable/disable transitions.
- Exported AMD helpers include `usb_hcd_amd_remote_wakeup_quirk()`, `usb_amd_hang_symptom_quirk()`, `usb_amd_prefetch_quirk()`, `usb_amd_quirk_pll_check()`, `usb_amd_quirk_pll_disable()`, `usb_amd_quirk_pll_enable()`, `usb_amd_dev_put()`, `sb800_prefetch()`, and `usb_amd_pt_check_port()`.
- Exported non-AMD helpers include `usb_asmedia_modifyflowcontrol()`, `uhci_reset_hc()`, `uhci_check_and_reset_hc()`, `usb_enable_intel_xhci_ports()`, and `usb_disable_xhci_ports()`.
- Handoff helpers are mostly local: `quirk_usb_handoff_uhci()`, `quirk_usb_handoff_ohci()`, `ehci_bios_handoff()`, `quirk_usb_disable_ehci()`, `quirk_usb_handoff_xhci()`, and `quirk_usb_early_handoff()`.
- `ehci_dmi_nohandoff_table` lists systems that skip EHCI BIOS handoff due to known firmware hangs or delays.

## Control Flow
- AMD quirk callers first enter `usb_amd_find_chipset_info()`. It probes the SMBus device to identify the southbridge generation, optionally finds northbridge devices for PLL manipulation, computes `need_pll_quirk`, and commits global state under `amd_lock`. Repeated users increment `probe_count`; `usb_amd_dev_put()` decrements it and drops PCI references when the last user leaves.
- `usb_amd_quirk_pll()` maintains `isoc_reqs` as a nested disable counter. The first disable request clears or sets chipset-specific A-link/PCIe power-management bits; matching enable requests restore them only when the counter reaches zero.
- `usb_amd_pt_check_port()` probes Promontory signature registers, selects a disabled-port register based on device ID, and returns true when the BIOS-marked bit indicates the port is disabled.
- `usb_asmedia_modifyflowcontrol()` waits for the ASMedia command engine to become writable, sends a write-register command/address pair, waits again, then sends the flow-control data payload.
- UHCI handoff checks whether I/O space is enabled, locates an I/O BAR, validates legacy/control/interrupt state in `uhci_check_and_reset_hc()`, and performs a hard reset through `uhci_reset_hc()` when needed.
- OHCI handoff maps BAR0, handles ownership-change request if interrupt routing is still controlled by firmware, disables interrupts, forces USB reset state, performs a controller reset, preserves/restores `OHCI_FMINTERVAL` except for a known ULi controller, and unmaps the BAR.
- EHCI handoff maps BAR0, walks EHCI extended capabilities, performs BIOS semaphore handoff through `ehci_bios_handoff()`, disables legacy SMIs, clears `CONFIGFLAG` if firmware owned the controller, then halts EHCI and disables interrupts.
- xHCI handoff maps BAR0, locates the xHCI legacy support extended capability, requests OS ownership when BIOS owns the controller, disables legacy SMI bits, optionally switches Intel ports to xHCI, waits for controller-not-ready to clear, stops the controller, waits for halt, and unmaps.
- `quirk_usb_early_handoff()` is the PCI fixup entry. It skips known exceptions, enables the PCI device, dispatches by USB controller class, then disables the PCI device.

## Dependencies
- PCI config-space and device-reference APIs: `pci_get_device()`, `pci_dev_put()`, config reads/writes, BAR resource helpers, `pci_enable_device()`, `pci_disable_device()`, and `for_each_pci_dev()`.
- MMIO and port I/O: `pci_ioremap_bar()`, `ioremap()`, `iounmap()`, `readl()`, `writel()`, `inb/outb`, `inw/outw`, and `inl/outl`.
- ACPI/DMI/OF checks are used for platform-specific handoff exceptions.
- `xhci-ext-caps.h` supplies xHCI extended capability offsets and bit definitions.
- Conditional compilation gates AMD quirk code behind `CONFIG_USB_PCI_AMD`, UHCI I/O reset code behind `CONFIG_HAS_IOPORT` and `CONFIG_USB_UHCI_HCD`, and the whole early handoff export surface behind PCI USB configuration.

## Integration Points
- The final PCI fixup attaches to class `PCI_CLASS_SERIAL_USB` and subclass range length `8`, so it can run for UHCI/OHCI/EHCI/xHCI devices before their normal drivers claim them.
- Exported symbols are consumed by USB HCD drivers that need chipset-specific behavior, especially AMD PLL/prefetch/wakeup decisions and Intel/ASMedia/xHCI port routing helpers.
- Intel xHCI routing depends on detecting an Intel EHCI companion and on `CONFIG_USB_XHCI_HCD`; if xHCI support is absent, the helper explicitly routes ports back to EHCI.
- DMI and OF checks prevent handoff on systems where the generic path is known to be unsafe or unnecessary.

## Risks
- The AMD global state uses PCI device references and a manual `probe_count`; callers must pair quirk use with `usb_amd_dev_put()` or references and state can persist incorrectly.
- Early handoff code writes controller registers before normal drivers initialize, so incorrect class/vendor matching or broken firmware behavior can leave controllers halted, reset, or with ports routed away.
- xHCI and EHCI handoff intentionally assume control after timeout; this is necessary for buggy firmware but can hide hardware that is genuinely not responding.
- Several quirk paths rely on chipset-specific magic registers. Unsupported revisions or undocumented behavior could make writes ineffective or harmful.
- `usb_amd_quirk_pll()` decrements `isoc_reqs` on enable without an explicit underflow guard in this file; callers must keep disable/enable balanced.
- Raspberry Pi 4 and Netlogic bypasses demonstrate that class-based handoff is not universally safe.

## Test/Build Signals
- Build coverage should include both `CONFIG_USB_PCI_AMD=y` and disabled configurations, plus UHCI with and without I/O port support, because large parts of the file are conditional.
- Runtime handoff warnings are important signals: EHCI BIOS handoff failed, xHCI BIOS handoff failed, xHCI hardware not ready, or xHCI did not halt indicate firmware/hardware paths being exercised.
- Intel port routing can be checked by debug messages showing USB 3.0 and USB 2.0 configurable/enabled port masks.
- AMD paths can be checked by observing exported helper return values for known chipset generations and by balancing `usb_amd_quirk_pll_disable()`/`usb_amd_quirk_pll_enable()` around isochronous activity.
