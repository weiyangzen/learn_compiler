# Research: sources/linux/include/linux/iio/adc/ad_sigma_delta.h

## Purpose
This header defines the support-library contract for Analog Devices sigma-delta ADC drivers.

## Important APIs/Data Structures
`enum ad_sigma_delta_mode` describes continuous, single, idle, and powerdown modes. `struct ad_sd_calib_data` describes calibration mode/channel pairs. `struct ad_sigma_delta_info` supplies driver callbacks and device options, including channel selection, status append, mode changes, disabling channels, sample postprocessing, register support, IRQ shape, SPI offload support, and reset clocks. `struct ad_sigma_delta` stores SPI, trigger, completion/IRQ state, sequencer slots, sample buffers, optional SPI offload objects, and aligned DMA transfer buffers.

## Control Flow
Device drivers initialize the library with `ad_sd_init()`, optionally reset/calibrate, set channels/modes through callbacks, perform single conversions, and set up buffers/triggers. Inline wrappers call optional callbacks when present and otherwise succeed with no action.

## Dependencies
It includes `linux/iio/iio.h` and relies on SPI, GPIO, completion, trigger, and SPI offload types from including compilation units.

## Integration Points
ADI sigma-delta ADC drivers use this header for register I/O, calibration, trigger validation, buffered capture, and optional SPI offload integration.

## Risks
Callback optionality can hide missing device-specific operations. DMA buffer alignment and status-appended sample sizing must match channel scan definitions. IRQ disable/enable and bus-lock state require careful sequencing.

## Test/Build Signals
Build sigma-delta ADC drivers. Runtime signals include register read/write, reset, calibration, single conversion, triggered buffer capture, trigger validation, and SPI offload paths where supported.
