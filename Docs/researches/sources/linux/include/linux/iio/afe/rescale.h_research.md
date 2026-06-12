# Research: sources/linux/include/linux/iio/afe/rescale.h

## Purpose
This header defines the internal data model and scale/offset helpers for IIO analog front-end rescale devices.

## Important APIs/Data Structures
`struct rescale_cfg` binds an IIO channel type to a property parser callback. `struct rescale` stores the selected config, source `iio_channel`, exposed `iio_chan_spec`, ext-info pointer, processed/raw flag, numerator, denominator, and offset. APIs include `rescale_process_scale()` and `rescale_process_offset()`.

## Control Flow
The rescale driver parses properties into a `rescale`, reads scale/offset from the source channel, and calls the helpers to combine source values with numerator, denominator, and offset before exposing adjusted IIO attributes.

## Dependencies
It includes `linux/types.h` and `linux/iio/iio.h`, and forward-declares `struct device` and `struct rescale`.

## Integration Points
Voltage dividers, current shunts, amplifiers, temperature transducers, and other simple analog transformations use this contract to adapt provider channels into board-level units.

## Risks
Wrong numerator/denominator/offset values produce systematically wrong measurements. Helper users must preserve IIO value type semantics and avoid overflow or divide-by-zero.

## Test/Build Signals
Build the IIO rescale AFE driver. Runtime signals include raw-to-rescaled reads, scale reporting, and firmware/platform data parsing tests.
