# Research: sources/linux/drivers/media/platform/atmel/atmel-isi.h

## Purpose
This header defines register offsets, bitfields, DMA control bits, and platform-data flags used by the Atmel ISI driver.

## Important APIs/data structures
Important definitions include `ISI_CFG1`, `ISI_CFG2`, `ISI_CTRL`, `ISI_STATUS`, interrupt registers, DMA channel registers, frame-size masks, YCC swap modes, grayscale/RGB controls, transfer-done bits, and DMA descriptor control bits. `struct isi_platform_data` stores embedded sync, signal polarity, clock sampling, full mode, data-width flags, and frame-rate divider information.

## Control flow
The header has no executable control flow. Runtime control flow in `atmel-isi.c` writes these constants into ISI registers during bus setup, geometry configuration, DMA start, interrupt handling, reset, and disable operations.

## Dependencies
It includes `<linux/types.h>` for fixed-width integer types. The definitions are hardware-specific and are consumed by the Atmel ISI C implementation in this subset.

## Integration points
`atmel-isi.c` uses the register constants to program image size, preview size, decimation, sync polarity, DMA descriptor fetch, channel enable, and interrupt mask/status handling. `struct isi_platform_data` is populated from OF endpoint flags by the driver.

## Risks
Bitfield definitions must match the ISI hardware revision expected by the driver. Incorrect offsets or masks would cause subtle capture failures, especially around DMA channel selection and reset/disable completion. The data-width flags are limited to 8-bit and 10-bit cases in this driver.

## Test/build signals
Compile-time success of `atmel-isi.c` validates that all referenced constants are available. Runtime signals are indirect: correct sync polarity, frame sizing, DMA completion, and reset/disable interrupts indicate these definitions match the hardware.
