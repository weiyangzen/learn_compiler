# Research: sources/linux/drivers/mfd/iqs62x.c

## Purpose
This I2C MFD driver supports Azoteq IQS620A/621/622/624/625 multifunction sensors. It validates product and calibration data, optionally loads firmware records, initializes sensor event behavior, broadcasts events through a notifier chain, and registers model-specific child devices.

## Important APIs/Data Structures
`struct iqs62x_fw_rec` and `struct iqs62x_fw_blk` represent parsed firmware records and pending register writes. `iqs62x_events` exports event descriptors. `iqs62x_devs` describes each supported product: product/software numbers, subdevices, calibration registers, masks, firmware name, interval settings, and event register maps.

## Control Flow
Probe allocates core state, initializes notifier and completions, creates an I2C regmap, reads product info, matches against known devices and calibration registers, then asynchronously requests firmware. Firmware load parses records, initializes the device, requests a threaded IRQ, waits for ATI completion, and registers child devices. IRQ handling snapshots the event window, decodes flags, reinitializes after reset, completes ATI transition, and calls the notifier chain.

## Dependencies
It depends on I2C, firmware loading, regmap, completions, notifier chains, MFD core, OF matching, unaligned helpers, and IQS62x public register/event definitions.

## Integration Points
Children include keys, PWM, temperature, ALS, and position drivers depending on model. Child drivers consume exported `iqs62x_events` and notifier data from the core.

## Risks
Initialization is asynchronous, so remove and suspend wait for `fw_done`. Firmware parsing validates record sizes carefully, but product mismatch, missing Hall calibration, or uncalibrated devices can abort probe. Event delivery is held until ATI completes.

## Test/Build Signals
Runtime signals include recognized product/software numbers, successful firmware parse or fallback without firmware, ATI completion within two seconds, IRQ request success, and expected child devices for the detected model.
