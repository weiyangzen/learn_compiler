# Research: sources/linux/include/linux/irqchip/irq-renesas-rzv2h.h

## Purpose
This header declares a Renesas RZ/V2H(P) ICU helper for registering DMAC request-number mappings.

## Important APIs and Data Structures
`RZV2H_ICU_DMAC_REQ_NO_DEFAULT` defines the default request number `0x3ff`. `rzv2h_icu_register_dma_req()` registers a DMAC index, DMAC channel, and request number against an ICU platform device when `CONFIG_RENESAS_RZV2H_ICU` is enabled; otherwise it is an inline no-op.

## Control Flow
DMA or platform setup code calls the helper with the ICU platform device and channel tuple. The enabled implementation records or programs ICU routing for that DMA request.

## Dependencies
The header depends on `linux/platform_device.h` and the RZ/V2H ICU configuration option.

## Integration Points
It integrates Renesas RZ/V2H(P) ICU interrupt/request routing with DMAC setup.

## Risks
Disabled builds silently discard registration. Wrong request or channel values prevent DMA request routing.

## Test/Build Signals
Builds should cover ICU enabled and disabled. Runtime tests should validate DMAC request registration and DMA-driven interrupt behavior on RZ/V2H(P) platforms.
