# Research: sources/linux/drivers/usb/host/uhci-hcd.h

## Purpose
`uhci-hcd.h` is the common private header for the UHCI host-controller implementation. It defines UHCI hardware register offsets and bits, descriptor pointer encodings, DMA descriptor structures, skeleton queue constants, root-hub state, controller-private state, URB-private state, register accessors, endian conversion helpers, and SoC-specific register mapping helpers.

## Important APIs and Data Structures
- Register definitions cover `USBCMD`, `USBSTS`, `USBINTR`, frame-list registers, port-status registers, and PCI legacy/resume registers.
- Pointer helpers `UHCI_PTR_*`, `LINK_TO_QH()`, and `LINK_TO_TD()` encode UHCI hardware schedule links.
- `struct uhci_qh` models hardware queue headers plus software queue, endpoint, bandwidth, phase, state, and toggle bookkeeping.
- `struct uhci_td` models transfer descriptors plus DMA address, URB list membership, and frame-list placement.
- Skeleton constants define unlink, iso, interrupt, async, and terminating QHs.
- `enum uhci_rh_state` defines reset, suspended, auto-stopped, resuming, suspending, running, and no-device running states.
- `struct uhci_hcd` holds all controller state: register base, DMA pools, frame list, skeletons, locks, root-hub state, schedule-scan flags, silicon quirks, bandwidth tables, clock/reset handles, and bus-specific callbacks.
- `struct urb_priv` links an URB to a QH and its TD list.

## Control Flow
This header does not run by itself. Its inline register accessors select I/O-port access for PCI-only builds, or choose between PCI I/O, Aspeed remapped MMIO offsets, big-endian MMIO, and normal MMIO for non-PCI support. Endian helpers convert descriptor fields between CPU and UHCI descriptor byte order. The common driver uses these helpers throughout reset, schedule construction, URB submission, schedule scanning, and hub handling.

## Dependencies
The header depends on Linux list, USB, clock, reset-control consumer declarations, I/O accessors, DMA types, byte-order types, and compile-time UHCI configuration options such as `CONFIG_USB_UHCI_SUPPORT_NON_PCI_HC`, `CONFIG_USB_UHCI_BIG_ENDIAN_MMIO`, `CONFIG_USB_UHCI_BIG_ENDIAN_DESC`, and `CONFIG_USB_UHCI_ASPEED`.

## Integration Points
All UHCI source files in this group include or are included after this header. Bus glue sets fields in `struct uhci_hcd` and relies on the register accessors to target PCI, GRLIB, generic MMIO, or Aspeed controllers. Queue code relies on QH/TD layout and 16-byte alignment. Hub code relies on port status definitions and root-hub state. Debug code decodes the same fields for diagnostics.

## Risks
Incorrect compile-time configuration can select unsuitable register accessors. Big-endian descriptor and MMIO modes must match hardware or the DMA schedule will be unreadable. The Aspeed remap returns `readl()` values even for byte/word helpers, so callers must tolerate the SoC-specific implementation style. QH and TD hardware fields are asynchronously updated by the controller and require `READ_ONCE()` accessors for correctness.

## Test and Build Signals
Build signals include sparse/endian type correctness for `__hc32` and `__hc16`, availability of I/O-port accessors where configured, and clean compilation for PCI-only and non-PCI variants. Runtime signals include correct register reads, proper port-count detection, working DMA schedule links, and stable operation on little-endian PCI, big-endian GRLIB, and Aspeed platform controllers.
