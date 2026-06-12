# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_dev.h

## Purpose
This header defines the generic Komeda hardware-device contract, event masks, chip callback table, display mode constants, and exported lifecycle functions.

## Important APIs/data structures
Key structures are `struct komeda_chip_info`, `struct komeda_events`, `struct komeda_dev_funcs`, and `struct komeda_dev`. Event definitions group info, warning, and error bits. Display modes include inactive, display 0, display 1, and dual-display. APIs include `komeda_dev_create()`, `komeda_dev_destroy()`, `dev_to_mdev()`, `komeda_print_events()`, `komeda_dev_resume()`, `komeda_dev_suspend()`, and D71 identification.

## Control flow
The header defines callback flow rather than implementing it: generic code calls chip functions for format table setup, resource enumeration, IRQ decode, vblank toggles, opmode changes, flushes, IOMMU connection, and register dumps.

## Dependencies
It includes Linux device/clock headers, generic pipeline definitions, product ID helpers, and format capability structures.

## Integration points
This is the central type boundary between platform driver, generic KMS, generic pipeline state, and chip-specific D71 implementation.

## Risks
Event bit assignments and callback semantics are shared contracts. If chip callbacks are missing or return inconsistent event/flush behavior, KMS commit and vblank handling fail.

## Test/build signals
Build signals are successful compilation of generic and D71 code against the callback table. Runtime signals include correct event printing, mode switching, flush completion, and debugfs/sysfs device reporting.
