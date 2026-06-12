# Research: sources/linux/include/linux/acpi_amd_wbrf.h

## Purpose
This header defines the AMD ACPI Wifi Band Exclusion Interface for sharing active frequency ranges between producers and consumers.

## Important APIs/Data Structures
`struct freq_band_range` stores start/end frequencies in Hz. `struct wbrf_ranges_in_out` carries up to `MAX_NUM_OF_WBRF_RANGES` ranges. APIs check producer/consumer support, add/remove records, retrieve active bands, and register/unregister notifiers. `WBRF_CHANGED` is the notifier action.

## Control Flow
Producer devices add or remove ranges through ACPI WBRF methods. Consumer devices retrieve the current bands and listen for notifier changes. Disabled builds return `false` or `-ENODEV`.

## Dependencies
It depends on `struct device`, notifier blocks, ACPI implementation behind `CONFIG_AMD_WBRF`, and 64-bit frequency units.

## Integration Points
Wireless and platform drivers use it to coordinate interference-avoidance frequency exclusions.

## Risks
Range count must not exceed the fixed array. Producers and consumers must check support before assuming firmware methods exist. Frequency units and range boundaries must be consistent across drivers.

## Test/Build Signals
Build both WBRF-enabled and disabled configurations. Runtime signals include producer add/remove success, notifier delivery, and consumer retrieval of updated band lists.
