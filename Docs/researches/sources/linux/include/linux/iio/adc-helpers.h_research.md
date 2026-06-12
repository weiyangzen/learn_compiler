# Research: sources/linux/include/linux/iio/adc-helpers.h

## Purpose
This header provides small helper APIs for ADC drivers that derive channel information from firmware properties.

## Important APIs/Data Structures
`iio_adc_device_num_channels()` returns `device_get_child_node_count(dev)`. `devm_iio_adc_device_alloc_chaninfo_se()` allocates channel info for single-ended ADC channels and returns an `iio_chan_spec` array plus a channel count.

## Control Flow
Drivers count firmware child nodes, allocate managed channel descriptors, and then use the descriptors during IIO device registration. Resource management is tied to the device lifetime.

## Dependencies
It includes `linux/property.h` and forward-declares `struct device` and `struct iio_chan_spec`.

## Integration Points
ADC probe paths using firmware-described channels include this helper to reduce duplicate child-node parsing and channel allocation.

## Risks
The channel count depends entirely on firmware child nodes. Drivers must handle zero channels and allocation failures. The helper name implies single-ended allocation; differential layouts need different handling.

## Test/Build Signals
Build ADC drivers using firmware properties. Runtime signals include probe on device tree or ACPI-described ADCs and correct IIO channel enumeration.
