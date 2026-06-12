# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_iudma.h

## Purpose
This header defines the basic internal UDMA descriptor format used by BCM63xx networking and USB paths. It gives the descriptor structure and the bit layout for transfer ownership, framing, wrap handling, USB zero-length semantics, and RX/TX error status.

## Important APIs/Data Structures
The core data structure is `struct bcm_enet_desc`. Important macros include `DMADESC_LENGTH_*`, owner/SOP/EOP/wrap bits, USB zero/nozero bits, and the status/error bits grouped under `DMADESC_ERR_MASK`.

## Control Flow
Drivers fill descriptor rings by encoding length and control bits in `len_stat` and writing the DMA buffer address. Hardware toggles ownership and status bits as transfers proceed, and interrupt/polling code interprets the same fields to reclaim buffers and detect errors.

## Dependencies
The header includes `linux/types.h` and is otherwise self-contained. It is intended for use by Ethernet and USB-device drivers that implement the actual DMA-ring logic.

## Integration Points
It integrates directly with the DMA-related fields in `bcm63xx_dev_enet.h` and `bcm63xx_dev_usb_usbd.h`. It is the low-level descriptor contract shared by those higher-level registration and driver layers.

## Risks
The structure is tiny and generic, so consumers must know whether the descriptor is being used in an Ethernet or USB context when interpreting low-order control bits. Ownership and wrap bugs here typically produce hangs or data corruption rather than clean failures.

## Test/Build Signals
Build signals are minimal. Runtime validation is correct RX/TX ring turnover, expected SOP/EOP handling, and meaningful reporting of CRC, overflow, and underrun faults.
