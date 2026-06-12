# Research: sources/linux/include/linux/usb/usb338x.h

## Purpose
Describes register layouts and bit fields for the PLX/Broadcom USB338x USB device controller family. It extends the net2280-style gadget-driver register model for SuperSpeed-specific blocks.

## Important APIs/Data Structures
Important data structures are `usb338x_usb_ext_regs`, `usb338x_fifo_regs`, `usb338x_ll_regs`, and `usb338x_pl_regs`. The header defines offsets and bit positions for scratch/status, endpoint configuration, USB2/USB3 core control, FIFO sizing, link-layer power management, LFPS timing, endpoint status, and sequence handling.

## Control Flow
The gadget controller driver maps device registers, programs endpoint FIFO and protocol-layer configuration, manages USB2/USB3 enable and link power states, and uses the bit definitions to handle endpoint initialization and link-layer quirks.

## Dependencies
Includes `linux/usb/net2280.h`, sharing the broader NetChip gadget register model. It depends on memory-mapped I/O accessors and gadget-controller code for actual register operations.

## Integration Points
Integrated by USB gadget controller support for USB3380/USB338x devices. The definitions connect endpoint configuration, FIFO allocation, link power management, and protocol-layer status handling to the generic USB gadget stack.

## Risks
Bit-position mistakes can misconfigure endpoint direction, type, FIFO layout, or link timing. Hardware errata fields such as LFPS timer workaround values must be preserved. Register structs must match device documentation and not be used as portable on-wire formats.

## Test/Build Signals
Build coverage comes from the USB338x/net2280 gadget driver. Runtime signals include successful endpoint enablement, SuperSpeed enumeration, transfer completion, power-state transitions, and stress tests across bulk, interrupt, and isochronous endpoints.
