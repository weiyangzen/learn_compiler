# Research: sources/linux/drivers/iio/adc/cpcap-adc.c

## Purpose

This file implements the Motorola CPCAP PMIC ADC as an IIO driver. It exposes 18 logical channels spanning battery temperature, battery voltage/current, VBUS, die temperature, USB ID, bank1 auxiliary channels, and two remuxed channels. It performs calibration, phasing, and processed-value conversion for several channels.

## Important APIs/Data Structures

`struct cpcap_adc` stores the CPCAP regmap, device, vendor id, ADC done IRQ, access mutex, timing table, waitqueue, and completion flag. `struct cpcap_adc_request` carries per-read channel, bank index, timing mode, phasing table, conversion table, and result.

The channel table `cpcap_adc_channels` uses `CPCAP_CHAN` to expose raw and processed info for each logical channel. `bank_phasing` defines alignment/range constraints, and mutable `bank_conversion` stores conversion type, calibration offset, scaling, and offset. Timing profiles are supplied by OF match data through `mapphone_adc` and `mot_adc`.

The IIO callback is `cpcap_adc_read`, registered in `cpcap_adc_info`.

## Control Flow

Probe matches one of the CPCAP ADC compatibles, requires match data timing settings, gets the parent regmap, reads the CPCAP vendor, requests the `adcdone` threaded IRQ, calibrates charge and battery current channels, and registers the IIO device with direct mode plus software-buffer capability.

The IRQ thread disables further ADC trigger interrupts, sets `done`, and wakes the waitqueue. Calibration runs up to five attempts per current channel, switches the ADC into calibration mode, reads calibration registers twice, checks thresholds and drift for ST vendor parts, and updates `bank_conversion[channel].cal_offset`.

For a raw or processed read, `cpcap_adc_init_request` maps the logical channel to a bank index, `cpcap_adc_start_bank` programs bank/mux/timing bits and waits for the ADC done IRQ, and the driver reads the corresponding result register. Processed reads use `cpcap_adc_read_bank_scaled`, which applies TI-vendor calibration register refresh, masks to 10 bits, phases the result, then converts it. Battery temperature and AD3 temperature use lookup or vendor-specific formulas.

After each read, `cpcap_adc_stop_bank` restores ADCC1/ADCC2 defaults.

## Dependencies

The driver depends on the parent Motorola CPCAP MFD/regmap, platform/OF matching, named IRQ `adcdone`, waitqueues, IIO core, and CPCAP vendor/register helper APIs from `linux/mfd/motorola-cpcap.h`.

## Integration Points

The driver is an MFD child selected by compatibles such as `motorola,mapphone-cpcap-adc` or `motorola,mot-cpcap-adc`, where match data supplies ADC timing constants. Userspace reads raw or processed IIO channel attributes. Vendor-specific behavior distinguishes TI and ST CPCAP variants during calibration and die-temperature conversion.

## Risks

The conversion table is mutable global state because calibration updates `bank_conversion`; this is safe for a single hardware instance but would be risky if multiple CPCAP ADC instances with different calibration existed. The code comments note limited public documentation for timing settings and a temperature-table duplicate entry, so changes require hardware validation.

Error handling in read paths restores state only after the point where `cpcap_adc_stop_bank` is called; failures before stop can leave register state dependent on later reads or reset defaults. The probe rejects generic `motorola,cpcap-adc` without match data by returning `-ENODEV`, so compatible ordering matters.

## Test/Build Signals

Build coverage requires CPCAP MFD, IIO, regmap, and interrupt support. Runtime checks should verify calibration logs or offsets, raw and processed reads for bank0/bank1/remuxed channels, timeout retry behavior when `adcdone` does not arrive, vendor-specific ST/TI paths, and default register restoration after reads. Device-tree tests should include compatibles with timing match data.
