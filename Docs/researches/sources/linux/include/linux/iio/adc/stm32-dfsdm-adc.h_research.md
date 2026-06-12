# Research: sources/linux/include/linux/iio/adc/stm32-dfsdm-adc.h

## Purpose
This header exposes the buffer-callback API for STM32 DFSDM ADC integration with audio-style consumers.

## Important APIs/Data Structures
The APIs are `stm32_dfsdm_get_buff_cb()` and `stm32_dfsdm_release_buff_cb()`. The callback receives a data pointer, byte size, and private pointer for buffered DFSDM samples.

## Control Flow
Consumers register a callback against an `iio_dev`, receive buffered data through the driver, and later release the callback binding.

## Dependencies
It includes `linux/iio/iio.h` for `struct iio_dev` and relies on size types from the kernel environment.

## Integration Points
STM32 DFSDM ADC and audio/filter integration points include this file when an external consumer needs direct buffered sample callbacks from the IIO device.

## Risks
Callback lifetime is the main risk: registration and release must be balanced, and callbacks must tolerate the context and buffer size supplied by the DFSDM driver.

## Test/Build Signals
Build STM32 DFSDM ADC support. Runtime signals include callback registration, data delivery with expected sizes, release behavior, and normal IIO sampling.
