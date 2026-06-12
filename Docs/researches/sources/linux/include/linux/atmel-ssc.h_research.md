# Research: sources/linux/include/linux/atmel-ssc.h

## Purpose
This header defines the Atmel Synchronous Serial Controller (SSC) platform data, device representation, request/free API, register offsets, bitfield definitions, and raw register access macros.

## Important APIs and Data Structures
`struct atmel_ssc_platform_data` carries DMA usage and FSLEN extension support. `struct ssc_device` tracks list membership, physical base, mapped registers, platform device, platform data, clock, user count, IRQ, clock source flag, and sound DAI flag. APIs include `ssc_request()` and `ssc_free()`. The bulk of the file defines SSC control, clock, receive/transmit clock mode, frame mode, holding, compare, status, interrupt, PDC, and transfer-control register offsets plus field sizes and offsets. `SSC_BIT()`, `SSC_BF()`, `SSC_BFEXT()`, and `SSC_BFINS()` compose or extract fields. `ssc_readl()` and `ssc_writel()` perform raw MMIO access.

## Control Flow
Clients request an SSC by number, configure registers using the symbolic offsets/bitfields, and release it when done. Register access macros compute `base + SSC_reg` and perform raw reads/writes. Field macros mask and shift values for register composition.

## Dependencies
It includes `linux/platform_device.h`, `linux/list.h`, and `linux/io.h`. The device structure references DMA addresses, MMIO pointers, clocks, platform devices, and list nodes.

## Integration Points
The header integrates Atmel SSC users such as audio/I2S-like drivers, serial synchronous protocols, platform device setup, DMA/PDC configuration, and clock management.

## Risks
Raw register access bypasses endian or ordering helpers beyond `__raw_readl()`/`__raw_writel()`, so callers must know the hardware requirements. Field macros do not validate that values fit beyond masking. User-count and request/free lifetime must be balanced to avoid sharing conflicts. Some fields depend on SoC-specific FSLEN extension availability.

## Test and Build Signals
Build signals include SSC platform drivers and audio users. Runtime tests should verify request/free exclusivity, clock enablement, RX/TX configuration, interrupt status handling, PDC transfers, and correct behavior on SoCs with and without FSLEN extension support.
