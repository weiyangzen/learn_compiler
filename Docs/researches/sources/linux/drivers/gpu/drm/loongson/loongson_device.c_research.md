# Research: sources/linux/drivers/gpu/drm/loongson/loongson_device.c

## Purpose
Provides static chip descriptors and KMS operation tables for supported Loongson display controller variants.

## Important APIs/Data Structures
Defines `ls7a1000_kms_funcs`, `ls7a2000_kms_funcs`, `ls7a1000_gfx`, `ls7a2000_gfx`, and `lsdc_device_probe()`. Descriptors specify CRTC count, max pixel clock, max dimensions, cursor capabilities, pitch alignment, vblank counter availability, PLL register offsets, chip ID, and model string.

## Control Flow
Probe selection is table driven: the PCI driver passes a chip ID, and `lsdc_device_probe()` returns the matching `struct lsdc_desc`. The descriptor then controls KMS init callbacks and hardware limits.

## Dependencies
Depends on PCI headers, `lsdc_drv.h`, output, IRQ, plane, CRTC, I2C, and PLL definitions referenced by the function tables and register constants.

## Integration Points
This file is the variant-selection bridge between PCI IDs in `lsdc_drv.c` and KMS construction in `lsdc_modeset_init()`.

## Risks
The chip ID is used as an array index without range checking. Descriptor values such as pitch alignment and max clock directly affect mode validation and BO sizing expectations.

## Test/Build Signals
Build signal is linkage of all referenced KMS functions. Runtime signal is probe logging the selected model and using the right LS7A1000 or LS7A2000 operations.
