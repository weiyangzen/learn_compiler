# Research: sources/linux/drivers/platform/arm64/lenovo-yoga-c630.c

## Purpose
This file implements the Lenovo Yoga C630 EC I2C core driver. It exports simple register and UCSI accessors, dispatches EC events through a notifier chain, and creates auxiliary devices for power-supply and UCSI child drivers.

## Important APIs/Data Structures
`struct yoga_c630_ec` contains the I2C client, transaction mutex, and blocking notifier chain. Exported functions include `yoga_c630_ec_read8()`, `yoga_c630_ec_read16()`, `yoga_c630_ec_ucsi_get_version()`, `yoga_c630_ec_ucsi_write()`, `yoga_c630_ec_ucsi_read()`, and notifier register/unregister helpers. `yoga_c630_ec_request()` is the common locked request/response helper.

## Control Flow
Register reads build small request arrays and call `yoga_c630_ec_request()` under `ec->lock`. UCSI read/write functions directly access EC UCSI SMBus command registers under the same lock. The threaded IRQ requests the next EC event and calls the blocking notifier chain with the event id. Probe initializes state, requests the threaded IRQ, and creates PSY and UCSI auxiliary devices.

## Dependencies
The driver uses I2C SMBus block operations, mutexes, blocking notifiers, auxiliary bus helpers, and platform data from `linux/platform_data/lenovo-yoga-c630.h`.

## Integration Points
The OF compatible is `lenovo,yoga-c630-ec`; the I2C id is `yoga-c630-ec`. Auxiliary devices named by Yoga platform data are the main integration point for feature-specific child drivers. Exported GPL symbols allow those child modules to issue EC and UCSI commands.

## Risks
The visible source contains a duplicated line in `yoga_c630_ec_probe()` (`ret = devm_request_threaded_irq(dev, client->irq,` appears twice), which is a syntax-level compile blocker in this snapshot. The driver assumes SMBus block read return values are negative on failure and otherwise good enough; it does not check that returned block length equals requested length.

## Test/Build Signals
Build is controlled by `CONFIG_EC_LENOVO_YOGA_C630`, and compile testing should catch the duplicated IRQ-request line. Runtime validation should cover exported register reads, UCSI child behavior, notifier delivery from IRQs, and auxiliary device creation.
