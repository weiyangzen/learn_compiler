# Research: sources/linux/drivers/staging/media/deprecated/atmel/atmel-isc.h

## Purpose
`atmel-isc.h` is the shared private header for deprecated Atmel/Microchip ISC drivers. It defines the driver state model, format/pipeline descriptors, clock wrapper, control state, register offset mapping, and exported common APIs.

## Important APIs/data structures
- `struct isc_device` is the central driver object containing regmap, clocks, V4L2/vb2 state, DMA queues, current/try formats, controls, pipeline fields, subdevice list, product hooks, offsets, and format tables.
- `struct isc_clk`, `struct isc_buffer`, `struct isc_subdev_entity`, `struct isc_format`, `struct fmt_config`, `struct isc_ctrls`, and `struct isc_reg_offsets` define shared supporting state.
- Pipeline bit macros such as `WB_ENABLE`, `CFA_ENABLE`, `GAM_ENABLES`, `CSC_ENABLE`, and `SUB420_ENABLE` describe hardware processing stages.
- Exported declarations include `atmel_isc_interrupt()`, `atmel_isc_pipeline_init()`, `atmel_isc_clk_init()`, `atmel_isc_subdev_cleanup()`, and `atmel_isc_clk_cleanup()`.

## Control flow
The header defines the objects that platform probes fill before calling common initialization. Product-specific platform files set hooks and offsets in `struct isc_device`; the base code then consumes them during async completion, format negotiation, streaming, interrupt handling, and cleanup.

## Dependencies
It depends on common clock provider APIs, platform devices, V4L2 controls/devices, and vb2 DMA-contig types. It also relies on register definitions from `atmel-isc-regs.h` indirectly through fields and constants used by implementations.

## Integration points
This header is included by the common base, clock code, and both platform wrappers. It is the contract between product-specific files and generic V4L2/vb2 implementation.

## Risks
`struct isc_device` mixes hardware resources, media graph state, controls, locks, and product hooks; changing it has broad impact. Product wrappers must initialize every hook used by the base code or streaming can dereference NULL function pointers. Locking fields must stay aligned with their documented ownership boundaries.

## Test/build signals
Compile all deprecated Atmel ISC objects together to catch structure/API drift. Runtime signals are successful probe, async notifier completion, stream start/stop, and cleanup across both SAMA5D2 and SAMA7G5 variants.
