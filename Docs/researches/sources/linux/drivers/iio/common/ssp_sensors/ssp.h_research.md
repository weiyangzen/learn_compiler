# Research: sources/linux/drivers/iio/common/ssp_sensors/ssp.h

## Purpose
This private header defines Samsung SSP sensorhub constants, command IDs, firmware states, platform information, hub state, and function prototypes shared by SSP transport/device and IIO helper code.

## Important APIs/Data Structures
`struct ssp_sensorhub_info` describes board-specific firmware and magnetic calibration table data. `struct ssp_data` is the central hub state, including SPI device, work/timer objects, reset/AP/MCU GPIOs, sensor availability and enable masks, delays, calibration positions, firmware state, locks, pending message list, per-sensor IIO device pointers, and aligned header buffer. Numerous `SSP_MSG2SSP_*` constants define AP-to-hub instructions and commands.

## Control Flow
The header has no executable flow. Implementations use its constants to format SSP commands, track initialization/firmware/reset state, manage pending messages, and coordinate IIO sensor devices through the hub state.

## Dependencies
It includes delay, GPIO consumer, public SSP IIO common definitions, IIO core, and SPI headers.

## Integration Points
The Makefile-built SSP objects include this header. Declared functions include pending-list cleanup, command send, instruction send, IRQ message handling, chip ID/firmware/scanning queries, magnetic matrix setup, and refresh task scheduling.

## Risks
This is a broad private ABI: changes to `struct ssp_data` or command constants affect multiple SSP objects. Several fields are described as unknown/obsolete, so behavior is partly reverse-engineered. The aligned header buffer must preserve DMA/cache alignment expectations.

## Test/Build Signals
Build all SSP objects to catch structure/prototype drift. Runtime validation includes SPI communication, firmware revision/chip ID reads, sensor scanning, pending-list cleanup, reset/refresh scheduling, and correct IIO device registration for available sensors.
