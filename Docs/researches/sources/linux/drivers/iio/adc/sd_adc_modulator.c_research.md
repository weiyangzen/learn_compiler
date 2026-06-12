# Research: sources/linux/drivers/iio/adc/sd_adc_modulator.c

## Purpose

This file implements a generic sigma-delta modulator ADC representation. It supports a legacy one-channel hardware-buffer IIO device mode and a newer IIO backend mode that lets a frontend ADC consumer enable the modulator and read scale/offset metadata.

## Important APIs and Data Structures

- `iio_sd_mod_ch` describes a single unsigned 1-bit voltage channel.
- `struct iio_sd_backend_priv` stores an optional `vref` regulator and cached millivolt scale.
- `sd_backend_ops` provides backend `enable`, `disable`, and `read_raw` callbacks.
- `sd_backend_info` names the backend `sd-modulator` and advertises enable capability.
- `iio_sd_mod_register()` creates the legacy standalone IIO device.

## Control Flow

Probe first checks for `#io-backend-cells`. If absent, it registers a legacy `INDIO_BUFFER_HARDWARE` IIO device with the single 1-bit channel. If backend cells are present, it allocates backend private data, optionally gets a `vref` regulator without enabling it, reads its voltage when available, and registers an IIO backend. Backend enable and disable directly toggle `vref`; backend reads return cached scale in millivolts or zero offset.

## Dependencies

The driver depends on platform devices, firmware properties, optional regulators, IIO core, IIO backend APIs, and IIO triggered-buffer headers. Backend support is imported through the `IIO_BACKEND` namespace.

## Integration Points

OF compatibles are `sd-modulator` and `ads1201`. The presence of `#io-backend-cells` selects backend mode. An optional regulator named `vref` supplies scale information and is power-managed by backend enable/disable callbacks. Legacy mode exposes a hardware-buffer-capable IIO voltage channel.

## Risks

Backend mode returns scale as an integer millivolt value without a fractional/log2 form, so frontend assumptions must match this contract. If no VREF regulator exists in backend mode, scale defaults to zero. Legacy and backend mode are selected solely by firmware property presence. There is no conversion logic here; correctness depends on the consuming frontend or hardware buffer provider.

## Test and Build Signals

Build with IIO backend and regulator support. Runtime checks should cover legacy registration without `#io-backend-cells`, backend registration with and without `vref`, regulator enable/disable pairing, scale and offset reads, and compatible matching for both generic and ADS1201 names.
