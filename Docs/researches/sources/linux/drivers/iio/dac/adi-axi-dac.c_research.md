# Research: sources/linux/drivers/iio/dac/adi-axi-dac.c

## Purpose
This file implements the Analog Devices generic AXI DAC IP core as an IIO backend. It manages the FPGA-side DAC core, DMA output buffers, internal DDS tone controls, data-source selection, and a special AD3552R high-speed integration path that exposes bus-register helpers to a child platform device.

## Important APIs/Data Structures
The central state is `struct axi_dac_state`, holding the MMIO `regmap`, device pointer, mutex, core config register, sample clock, DAC clock rate, and matched `struct axi_dac_info`. `struct axi_dac_info` selects the expected AXI pcore version, backend info, DAC clock requirement, and child-node behavior. The file defines two backend operation tables: `axi_dac_generic_ops` for generic DDS/DMA backend use and `axi_ad3552r_ops` for AD3552R streaming/control support. IIO channel extension attributes expose `frequency0/1`, `scale0/1`, and `phase0/1` when DDS is enabled.

## Control Flow
Probe maps the platform MMIO resource into a regmap, disables the core, checks `ADI_AXI_REG_VERSION` against the compatible's expected major version, reads `AXI_DAC_CONFIG_REG`, sets R1 mode, initializes locking, and registers the IIO backend. For `adi,axi-ad3552r`, child nodes are validated and converted into platform devices with `ad3552r_hs_platform_data` callbacks. Runtime enable asserts reset/MMCM bits and polls DRP lock; disable writes reset low. DDS setters convert user frequency, scale, and phase into fixed hardware fields and then synchronize channels. Sample-rate changes preserve existing tone frequencies across clock-rate changes.

## Dependencies
The driver depends on Linux platform-device probing, `regmap-mmio`, clocks, firmware properties, mutex cleanup guards, IIO backend APIs, DMAengine-backed IIO buffers, and the local `ad3552r-hs.h` interface.

## Integration Points
It registers an IIO backend named either `axi-dac` or `axi-ad3552r`. Frontend drivers can request output buffers, enable/disable the backend, choose internal tone, DMA, or ramp sources, access debugfs registers, and in the AD3552R case drive a custom SPI-like bus through backend callbacks. Device tree compatibles are `adi,axi-dac-9.1.b` and `adi,axi-ad3552r`.

## Risks
Frequency math rejects zero sample rates and frequencies above Nyquist; stale `dac_clk` state would make DDS attributes invalid. AD3552R child-node handling accepts only `reg = 0`. Bus transactions depend on busy polling and can time out. `axi_dac_data_source_get()` switches on the whole register value instead of masking the data-select field, so unrelated bits in channel control register 7 would cause `-EIO`.

## Test/Build Signals
Build linkage is via `module_platform_driver(axi_dac_driver)`. Probe-time signals include version-mismatch errors, regmap initialization errors, clock acquisition failures, backend registration failure, and a success `dev_info()` showing the probed pcore version. Useful runtime validation includes DDS sysfs attribute round trips, DMA buffer setup, DRP lock polling, AD3552R child creation, and debugfs register access.
