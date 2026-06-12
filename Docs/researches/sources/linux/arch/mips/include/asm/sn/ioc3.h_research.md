# Research: sources/linux/arch/mips/include/asm/sn/ioc3.h

## Purpose
This header describes the SGI IOC3 multifunction PCI device register map, including serial, SuperIO, Ethernet, GPIO, parallel-port, keyboard/mouse, SSRAM, and bytebus-facing layouts.

## Important APIs/Data Structures
The important data structures are the nested register-layout structs: `ioc3_serialregs`, `ioc3_uartregs`, `ioc3_sioregs`, `ioc3_ethregs`, `ioc3_serioregs`, and the top-level `struct ioc3`. It also defines Ethernet receive-buffer and transmit-descriptor structures (`ioc3_erxbuf`, `ioc3_etxd`) and a large set of constants for PCI/SuperIO offsets, bytebus regions, descriptor field masks, and status bits such as `ERXBUF_*` and `ETXD_*`.

## Control Flow
There is no executable function body. The file instead fixes the memory layout and descriptor semantics that IOC3 drivers must follow: software maps the `struct ioc3` MMIO region, reads or writes nested sub-blocks for serial/Ethernet/SuperIO operation, interprets RX status bits from `ioc3_erxbuf`, and fills TX descriptors according to the `ETXD_*` masks.

## Dependencies
The header depends only on `<linux/types.h>` directly, but semantically it depends on precise IOC3 hardware layout and on external constants referenced later in the file such as `PP_BASE` or `IOC3_RAM_OFF` being visible where needed. The large use of fixed padding arrays shows it is tightly tied to device address spacing.

## Integration Points
IOC3 serial drivers, Ethernet drivers, SuperIO accessors, and any SGI platform code that touches keyboard/mouse, RTC, or bytebus devices all integrate through this shared layout header. `klconfig.h` also references IOC3 as a component type in the wider hardware-inventory model.

## Risks
This file is effectively a device ABI. Struct field ordering, union overlays, and padding arrays must match the hardware map exactly. Mistakes are especially dangerous in the top-level `struct ioc3`, where a wrong field offset shifts every later sub-block. The same applies to the RX/TX descriptor masks used by DMA-capable drivers.

## Test/Build Signals
Build signal: successful compilation of IOC3-consuming drivers and clean use of the register-layout structs in MMIO code. Runtime signals include working UART access, stable Ethernet DMA, and correct SuperIO peripheral behavior without register-offset mismatches.
