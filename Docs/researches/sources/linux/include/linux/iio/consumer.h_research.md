# Research: sources/linux/include/linux/iio/consumer.h

## Purpose
This header defines the in-kernel IIO consumer API used by non-IIO and IIO drivers to acquire channels, read or write values, use callback buffers, and access channel metadata.

## Important APIs/Data Structures
`struct iio_channel` binds an IIO device, channel spec, and consumer data. APIs cover single/all channel get/release, devm-managed variants, firmware-node lookup, callback buffer allocation/start/stop/watermark/channel queries, raw/average/processed reads, scaled processed reads, raw writes, generic attribute read/write, min/max/available values, type/offset/scale queries, raw-to-processed conversion, multiplication of IIO values, ext-info count/read/write, and label reading.

## Control Flow
Consumers acquire channels by device mapping or firmware node, perform direct reads/writes or set up callback buffers, and release resources explicitly or through devm. Processed reads fall back to raw plus scale/offset conversion when needed.

## Dependencies
It includes kernel types and `linux/iio/types.h`; it forward-declares device, fwnode, IIO device, and channel spec types.

## Integration Points
Regulators, power, thermal, hwmon, battery, and other drivers use this API to consume ADC/sensor channels without depending on provider internals.

## Risks
Consumers must handle `ERR_PTR()` returns and distinguish raw units from processed units. Callback functions must be safe in any context. Channel mappings and firmware names must match provider registration.

## Test/Build Signals
Build broad IIO consumer users. Runtime signals include devm cleanup, firmware channel lookup, raw/processed/scale reads, attribute writes, callback buffer start/stop, and ext-info access.
