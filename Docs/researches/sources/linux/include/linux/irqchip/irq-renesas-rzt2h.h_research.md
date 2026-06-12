# Research: sources/linux/include/linux/irqchip/irq-renesas-rzt2h.h

## Purpose
This header declares a Renesas RZ/T2H ICU helper for registering DMAC request-number mappings.

## Important APIs and Data Structures
`RZT2H_ICU_DMAC_REQ_NO_DEFAULT` defines the default request number `0x3ff`. `rzt2h_icu_register_dma_req()` registers a DMAC index, DMAC channel, and request number against an ICU platform device when `CONFIG_RENESAS_RZT2H_ICU` is enabled; otherwise it is an inline no-op.

## Control Flow
Platform or DMA setup code calls the helper after it has the ICU platform device and DMAC channel information. Enabled builds store or program the mapping in the ICU implementation.

## Dependencies
The header depends on `linux/platform_device.h` and the Renesas RZ/T2H ICU configuration option.

## Integration Points
It integrates Renesas ICU interrupt routing with DMAC request configuration.

## Risks
In disabled builds calls silently do nothing. Incorrect request numbers or channel indexes can break DMA trigger routing.

## Test/Build Signals
Builds should cover ICU enabled and disabled. Runtime tests should verify DMAC request registration and DMA interrupt/request behavior on RZ/T2H hardware.
