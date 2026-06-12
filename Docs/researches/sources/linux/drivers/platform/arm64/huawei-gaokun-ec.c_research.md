# Research: sources/linux/drivers/platform/arm64/huawei-gaokun-ec.c

## Purpose
This file implements the Huawei Matebook E Go "Gaokun" EC driver. It provides common EC transaction helpers, exports APIs for auxiliary power-supply and UCSI child drivers, reports lid events, registers temperature sensors through hwmon, exposes `fn_lock`, and participates in modern standby.

## Important APIs/Data Structures
`struct gaokun_ec` holds the I2C client, transaction mutex, notifier chain, hwmon and input devices, and suspend state. Request/response macros `MKREQ()`, `MKRESP()`, `REQ_LEN()`, and helper functions encode Huawei EC command sequences. Exported APIs include `gaokun_ec_read()`, `gaokun_ec_write()`, `gaokun_ec_read_byte()`, smart-charge helpers, UCSI helpers, notifier registration, and `gaokun_ec_psy_multi_read()`.

## Control Flow
All EC operations funnel through `gaokun_ec_request()`, which performs a write/read I2C transfer under `ec->lock`, interprets the first response byte as EC transaction status, and sleeps briefly after each command. Probe allocates state, initializes the mutex and notifier chain, registers a lid input device, creates power-supply and UCSI auxiliary devices, requests the EC IRQ, and registers a hwmon device. IRQ handling queries an event id, handles lid status locally, and forwards other events through the notifier chain. Suspend and resume send EC standby enter/exit commands, with resume retrying up to three times.

## Dependencies
The driver uses I2C, input, auxiliary bus, hwmon, notifier chains, mutexes, OF/I2C matching, and platform data from `linux/platform_data/huawei-gaokun-ec.h`.

## Integration Points
The OF compatible is `huawei,gaokun3-ec`; the I2C id is `gaokun-ec`. Auxiliary devices named by Gaokun platform data allow separate drivers to consume EC-backed PSY and UCSI functions. The notifier chain is the event distribution point for child features.

## Risks
In the visible source, `gaokun_ec_irq_handler()` calls `gaokun_ec_psy_read_byte()`, but no such function is defined in this listed file; the available helper is `gaokun_ec_read_byte()`. Unless supplied by an unlisted macro or header, this is a compile/link blocker. `gaokun_ec_request()` treats non-`ARRAY_SIZE(msgs)` I2C transfer returns directly as status, so positive short transfers become positive error-like values. Many command sequences are magic constants copied from firmware behavior, increasing regression risk.

## Test/Build Signals
Build is controlled by `CONFIG_EC_HUAWEI_GAOKUN`. Compile testing should catch the apparent `gaokun_ec_psy_read_byte` issue. Runtime validation should cover smart-charge exported APIs, UCSI reads/writes, lid IRQs, hwmon temperature channels, `fn_lock`, and suspend/resume EC standby commands.
