# Research: sources/linux/drivers/iio/adc/adi-axi-adc.c

## Purpose

This file implements the platform driver for Analog Devices generic AXI ADC FPGA IP cores. It registers IIO backend providers used by frontend ADC drivers for buffering, channel control, data formatting, calibration, IO delay tuning, test-pattern status, interface configuration, oversampling, and special bus access for AD7606-compatible child devices.

## Important APIs and Data Structures

- `struct axi_adc_info` describes expected IP version, backend info, child-node support, and optional platform data.
- `struct adi_axi_adc_state` stores matched info, MMIO regmap, device pointer, and a register-access mutex.
- `adi_axi_adc_ops`, `adi_ad485x_ops`, and `adi_ad408x_ops` expose backend operation tables for generic AXI ADC, AD485x, and AD408x variants.
- `axi_adc_enable()` and `axi_adc_disable()` manage reset/MMCM state and DRP lock polling.
- Backend callbacks configure channel format, enable channels, sample trigger edge, IO delay taps, PN test patterns, oversampling, lane count, interface type, DMAengine buffers, and debugfs register/status access.
- AD7606 bus helpers tunnel register reads/writes through the AXI raw config interface.

## Control Flow

Probe allocates state, maps the MMIO resource, initializes a 32-bit regmap, gets match data and the clock, forces the core disabled, reads and validates the IP version major number, registers the IIO backend, and optionally creates a child platform device from a `reg = <0>` child node for AD7606-style integrations. Frontend drivers later call backend ops: enable releases resets after DRP lock, buffer request creates a DMAengine buffer, calibration-related ops configure test patterns and query PN status, and channel ops manipulate per-channel control registers.

## Dependencies

The driver depends on platform-device infrastructure, MMIO regmap, clocks, firmware node helpers, IIO backend APIs, IIO DMAengine buffers, ADI AXI common version macros, and AD7606 bus-interface platform data. It imports `IIO_DMAENGINE_BUFFER` and `IIO_BACKEND`.

## Integration Points

OF compatibles select generic `axi-adc`, `axi-ad408x`, `axi-ad485x`, or `axi-ad7606x` behavior. Frontend IIO ADC drivers discover this provider through the IIO backend framework. DMA integration uses `dma-names` if present, otherwise `rx`. For AD7606, the driver creates a child platform device and passes register read/write callbacks as platform data.

## Risks

The backend is low-level infrastructure, so register bit mistakes affect multiple frontends. Probe checks only major IP version compatibility, allowing minor/patch differences by design. IO delay readback returning all ones is treated as `delay_clk` failure. Raw config reads/writes ignore individual regmap return values, which can mask lower-level access failures. Child-node handling accepts only `reg = 0` and rejects child nodes for backends that do not declare support.

## Test and Build Signals

Build should include platform driver support, IIO backend, DMAengine IIO buffers, and frontend users such as AD9467 or AD7606. Runtime tests should verify probe/version reporting, backend registration, reset enable/disable, DMA buffer request and teardown, channel enable/disable, data format settings, sample trigger edge switching, IO delay validation, PN test status debug output, AD485x packet/oversampling settings, AD408x filter/data alignment, and AD7606 child bus register access. Failure signals include MMIO/regmap init errors, clock errors, major-version mismatch, DRP lock timeout, invalid lane/tap values, and child creation failures.
