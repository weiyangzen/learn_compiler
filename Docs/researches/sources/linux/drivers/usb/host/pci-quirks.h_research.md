# Research: sources/linux/drivers/usb/host/pci-quirks.h

## Purpose
`pci-quirks.h` declares the USB PCI quirk helper interface used by host-controller drivers and other USB PCI code. It provides real prototypes when the relevant configuration is enabled and no-op/static-false fallbacks when a quirk family is not built.

## Important APIs/Data Structures
- Under `CONFIG_USB_PCI_AMD`, the header declares AMD-specific quirk helpers for remote wakeup, hang-symptom detection, prefetch handling, PLL disable/enable/check, reference release, SB800 prefetch programming, and Promontory disabled-port checks.
- When `CONFIG_USB_PCI_AMD` is not enabled, inline fallbacks return `false` or do nothing, allowing callers to compile without conditional code.
- Under `CONFIG_USB_PCI`, the header declares UHCI reset helpers, ASMedia flow-control modification, Intel xHCI port enabling, and generic xHCI port disabling.
- When `CONFIG_USB_PCI` is disabled, `struct pci_dev` is forward-declared and selected helpers become no-op inlines.

## Control Flow
- This header has no runtime control flow beyond compile-time configuration selection.
- Call sites can invoke AMD helpers unconditionally and receive either the implementation from `pci-quirks.c` or a harmless fallback.
- Call sites can similarly invoke ASMedia/xHCI disable helpers without depending on full PCI USB support, although `usb_enable_intel_xhci_ports()` and UHCI reset declarations only exist in the enabled branch.

## Dependencies
- The real declarations depend on `struct pci_dev` and `struct device` types supplied by Linux PCI/device headers in including files.
- The fallback branch forward-declares `struct pci_dev` for no-op xHCI/ASMedia helpers, reducing include pressure.
- The implementation source for these declarations is `pci-quirks.c` in this subset.

## Integration Points
- USB host-controller drivers include this header to use PCI quirk decisions without hard-wiring their own chipset probes.
- The header is a compatibility boundary between generic HCD code and optional PCI/AMD-specific behavior.
- The inline fallbacks preserve buildability for configurations where PCI USB or AMD quirk support is omitted.

## Risks
- Fallback behavior always returns no quirk and performs no hardware action. That is correct for non-PCI or unsupported builds but means callers must not expect quirk side effects unless the relevant config is enabled.
- `usb_hcd_amd_remote_wakeup_quirk()` has no fallback declaration in the non-AMD branch in this header, unlike the other AMD helpers. Any caller using it must itself be compiled only when the real declaration is available or provide another guard.
- The header does not include PCI or device headers itself, so including files must already have appropriate type declarations when using enabled prototypes.

## Test/Build Signals
- A good build signal is that HCD sources compile cleanly with `CONFIG_USB_PCI_AMD` both enabled and disabled.
- Another important build signal is that callers of `usb_hcd_amd_remote_wakeup_quirk()` are properly config-guarded because this header does not provide a disabled inline for that symbol.
- No direct runtime tests apply to the header alone; runtime behavior is validated through the helpers implemented in `pci-quirks.c`.
