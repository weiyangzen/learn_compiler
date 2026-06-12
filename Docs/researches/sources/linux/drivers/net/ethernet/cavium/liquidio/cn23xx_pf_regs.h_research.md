# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/cn23xx_pf_regs.h

## Purpose
This header defines CN23XX physical-function register offsets, bit masks, queue address macros, interrupt masks, BAR1 window macros, DPI registers, PTP/reset register addresses, and SR-IOV-related constants for LiquidIO PF support.

## Important APIs/Data Structures
- PCI config constants cover expansion BAR, PCIe capability/control/error registers, SR-IOV capability fields, and Function Dependency Link extraction.
- SLI window, scratch, IQ, OQ, mailbox, DMA, interrupt, MAC/PF, and BAR1 register macros map PF hardware resources.
- Queue macros such as `CN23XX_SLI_IQ_PKT_CONTROL64(iq)`, `CN23XX_SLI_OQ_PKT_INT_LEVELS(oq)`, and mailbox signature macros compute per-queue addresses.
- Interrupt masks group packet, DMA, PCIe/error, mailbox, and global PF interrupt sources into reusable masks.
- DPI and reset macros cover DMA engine setup and soft-reset/boot-state access.

## Control Flow
There is no executable control flow. The file is a register contract consumed by CN23XX PF setup and interrupt code.

## Dependencies
- Assumes kernel bit helpers such as `BIT`, `BIT_ULL`, and fixed-width integer types are available through including files.
- Used with LiquidIO CSR helpers that read/write BAR0 windows, BAR1 index registers, and direct PCI registers.

## Integration Points
- `cn23xx_pf_device.c` uses this header for queue setup, interrupt handling, SR-IOV PF/VF mailbox routing, PF number discovery, BAR1 index programming, reset, and DPI setup.
- The register layout complements the VF register header: PF macros include global MAC/PF, SR-IOV, and VF mailbox visibility that VFs cannot program directly.

## Risks
- Address macros encode stride and offset assumptions; a wrong base or shift affects every queue register access.
- Interrupt group masks combine many hardware sources, so adding or removing bits can change driver-level interrupt semantics.
- Endianness and 32-bit versus 64-bit access width must match the register definition used by the calling code.

## Test/Build Signals
- Compile-time coverage comes from `cn23xx_pf_device.c` and any PF management code that includes this header.
- Runtime validation is indirect: successful PF BAR mapping, queue bring-up, interrupt delivery, mailbox processing, SR-IOV layout, and reset behavior confirm these definitions align with hardware.
