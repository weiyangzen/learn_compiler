# Research: sources/linux/drivers/thermal/qcom/qcom-spmi-adc-tm5.c

## Purpose
`qcom-spmi-adc-tm5.c` implements Qualcomm SPMI PMIC ADC thermal monitor support for ADC-TM5, ADC-TM high-current, and ADC-TM5 gen2 hardware. It registers thermal zones for configured monitor channels, reads temperatures through IIO channels, programs warm/cool thresholds into PMIC registers, and updates thermal zones on PMIC threshold interrupts.

## Important APIs and Data Structures
`struct adc_tm5_data` describes a hardware generation: full-scale code, decimation/hw-settle tables, init/configure/disable/isr callbacks, IRQ name, and generation enum. `struct adc_tm5_chip` stores parent regmap, base address, channels, global sampling options, and gen2 mutex. `struct adc_tm5_channel` stores monitor channel number, ADC channel, IIO channel, prescale, calibration method, settle/decimation/average settings, and gen2 threshold flags. Thermal ops are `adc_tm5_get_temp()` and `adc_tm5_set_trips()`.

## Control Flow
Probe gets the parent regmap and `reg` base, obtains the IRQ, parses available child nodes into channels and per-channel IIO handles, runs the generation-specific init, registers thermal zones for channels described in DT, and requests the generation-specific threaded IRQ. Set-trips either disables a channel or programs thresholds. Gen1 writes an 8-byte monitor block and starts conversion; gen2 writes a shared register block under a mutex, requests conversion, and waits for firmware/PBS handshake. IRQ handlers read low/high status, clear gen2 status where needed, filter disabled or unregistered channels, and call `thermal_zone_device_update()`.

## Dependencies
The driver depends on a parent SPMI regmap, OF child channel descriptions, IIO processed reads, Qualcomm VADC common scaling helpers, unaligned little-endian helpers, mutexes, and thermal OF registration.

## Integration Points
Each child node supplies `reg` for the monitor channel and an `io-channels` reference to the PMIC ADC. Thermal zone IDs match monitor channel numbers. The thermal framework drives `.set_trips`; PMIC interrupts feed thermal updates. Hardware generation is selected by compatible strings `qcom,spmi-adc-tm5`, `qcom,spmi-adc-tm-hc`, and `qcom,spmi-adc-tm5-gen2`.

## Risks
High temperature corresponds to lower voltage/resistance thresholds, so threshold polarity is easy to invert. Gen2 configuration is serialized by a mutex because channel selection registers are shared. Some thermal zones may be absent and are skipped, leaving channels parsed but not monitored by thermal policy. ADC channel validation masks gen2 values differently from stored `adc_channel`. Handshake timeouts or status clear failures can leave monitoring stale.

## Test and Build Signals
Build coverage requires `CONFIG_QCOM_SPMI_ADC_TM5`, SPMI regmap, IIO, and QCOM VADC common code. Runtime success includes parsed child channels, thermal zones per used channel, IIO temperature reads returning `IIO_VAL_INT`, programmed trip thresholds, and PMIC IRQ updates. Failure signals include invalid channel numbers, missing IIO channels, bad decimation/settle properties, init errors, gen2 conversion handshake timeout, and `tzd register failed`.
