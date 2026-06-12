# Research: sources/linux/drivers/media/pci/mgb4/mgb4_trigger.c

## Purpose
`mgb4_trigger.c` exposes MGB4 trigger functionality through the Linux IIO trigger/device framework.

## Important APIs/Data Structures
Exports are `mgb4_trigger_create` and `mgb4_trigger_free`. The implementation creates an `iio_dev`, defines trigger-related channels/attributes, and uses MGB4 register access to configure or report trigger state.

## Control Flow
Core creates the trigger device after VIN/VOUT devices are set up and stores it in `mgbdev->indio_dev`. Removal frees it before video/core resources disappear. Attribute or buffer operations interact with FPGA trigger registers.

## Dependencies
It depends on Linux IIO APIs, MGB4 core state, and register helpers.

## Integration Points
Trigger support is tied to the same PCI device and video register block used by VIN/VOUT. It gives user space a non-V4L2 path to synchronize or inspect trigger behavior.

## Risks
Trigger register writes can affect video timing/capture behavior globally. Lifetime must be ordered before register unmap.

## Test/Build Signals
Runtime signals include IIO device registration, readable/writable trigger attributes as supported, and clean removal without dangling IIO references.
