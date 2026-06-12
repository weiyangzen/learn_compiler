# Research: sources/linux/drivers/mfd/sun6i-prcm.c

## Purpose

This file is the Allwinner PRCM MFD splitter. It registers clock, reset, and codec-analog subdevices over fixed memory-resource ranges for supported PRCM variants.

## Important APIs/Data Structures

- `struct prcm_data` holds the subdevice array and count for a variant.
- Resource arrays define offsets for AR100 clock, APB0 clock, gates, IR clock, reset controller, and codec analog blocks.
- `sun6i_a31_prcm_subdevs[]` and `sun8i_a23_prcm_subdevs[]` describe variant child devices.
- `sun6i_prcm_dt_ids[]` maps compatibles to `struct prcm_data`.
- `sun6i_prcm_probe()` registers the selected children.

## Control Flow

Probe matches the DT node, retrieves variant data, obtains the parent memory resource, and calls `mfd_add_devices()` with the selected child array and the parent resource as the resource base. The driver is registered as a built-in platform driver.

## Dependencies

The file depends on MFD core, platform device APIs, OF matching, and fixed PRCM register offsets.

## Integration Points

The driver binds to `"allwinner,sun6i-a31-prcm"` and `"allwinner,sun8i-a23-prcm"`. It creates child devices for clock providers, reset controller, IR clock, and on A23 the codec analog block, each with relative resources anchored to the parent PRCM memory range.

## Risks

The driver does not use devm-managed `mfd_add_devices()`, and no remove path is defined because it is built in. Child resources are fixed tables, so a SoC-specific offset mistake directly misroutes MMIO. Probe fails if the parent memory resource is absent.

## Test/Build Signals

Build should compile as a built-in platform driver with all child names. Runtime signals include successful child registration for both compatible strings, correct translated resources under the PRCM parent range, and functional clock/reset child binding.
