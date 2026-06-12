# Research: sources/linux/include/linux/iio/driver.h

## Purpose
This header exposes in-kernel IIO provider mapping registration APIs used by IIO drivers to advertise channels to consumers.

## Important APIs/Data Structures
It forward-declares `struct device`, `struct iio_dev`, and `struct iio_map`. APIs include `iio_map_array_register()`, `iio_map_array_unregister()`, and `devm_iio_map_array_register()`.

## Control Flow
Provider drivers create an array of `iio_map` entries, register it after the IIO device is ready, and unregister it during cleanup or rely on devm-managed cleanup.

## Dependencies
The file depends on IIO core map definitions available to implementation files and consumer-provider registration logic elsewhere.

## Integration Points
IIO ADC/sensor providers use this header to make named channels available to in-kernel consumers through `iio_channel_get()` and related APIs.

## Risks
Map entries must point to valid provider channels and consumer names. Unregister ordering matters so consumers do not resolve stale mappings during device removal.

## Test/Build Signals
Build IIO providers that register maps and consumers that resolve them. Runtime signals include channel lookup by consumer name, devm cleanup on probe failure, and provider removal without stale mappings.
