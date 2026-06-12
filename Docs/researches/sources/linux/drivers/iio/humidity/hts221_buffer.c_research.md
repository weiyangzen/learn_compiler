# Research: sources/linux/drivers/iio/humidity/hts221_buffer.c

## Purpose
This file provides triggered-buffer and data-ready interrupt support for the HTS221 IIO humidity/temperature driver.

## Important APIs/Data Structures
- DRDY register/mask definitions configure polarity, open-drain mode, and enable state.
- `hts221_trigger_ops` toggles the DRDY enable bit.
- `hts221_allocate_trigger()` creates and registers the IIO trigger and requests the hardware IRQ.
- `hts221_allocate_buffers()` installs the triggered buffer with preenable/postdisable enable control.

## Control Flow
Trigger allocation derives IRQ polarity from the IRQ type, configures active-low and open-drain bits, requests a threaded IRQ, allocates/registers a trigger, and assigns it as the default IIO trigger. The IRQ thread checks the status register for humidity data-ready and polls the trigger. The buffer handler reads humidity and temperature registers, pushes a timestamped scan, and notifies trigger completion.

## Dependencies
Uses regmap, IRQ helpers, firmware property `drive-open-drain`, optional ST sensor platform data, IIO triggers, triggered buffers, and `hts221_set_enable()` from the core.

## Integration Points
Called by `hts221_core.c` only when the bus device provides an IRQ. Exports buffer/trigger allocation functions through the shared header for the HTS221 core module.

## Risks
The IRQ handler assumes humidity data-ready implies both humidity and temperature are available. Open-drain configuration adds `IRQF_SHARED`, so board IRQ wiring must match. `iio_dev->trig` receives a trigger reference and must be managed by devm/IIO cleanup.

## Test/Build Signals
Build requires HTS221 plus IIO buffer/triggered buffer support. Runtime signals include successful IRQ request, trigger registration, DRDY status polling, and timestamped scan delivery.
