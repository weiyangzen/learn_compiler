# Research: sources/linux/drivers/misc/bh1770glc.c

## Purpose
Implements an I2C driver for ROHM BH1770GLC and OSRAM SFH7770 combined ambient light and proximity sensors, exposing a sysfs ABI for lux/proximity readings, thresholds, rates, calibration, and power state.

## Important APIs/Data Structures
`struct bh1770_chip` stores platform data, I2C client, regulators, mutex, wait queue, delayed proximity work, ALS correction/calibration state, proximity thresholds/rates/persistence, interrupt mode, and current readings. Important callbacks are `bh1770_probe`, `bh1770_remove`, `bh1770_irq`, PM callbacks, runtime PM callbacks, and many `DEVICE_ATTR` show/store methods.

## Control Flow
Probe allocates state, requires platform data, initializes defaults, gets and enables regulators, detects the chip by manufacturer/part registers, starts the chip, enables runtime PM, computes correction values, calls platform resource setup, creates the sysfs group, requests a threaded IRQ, then disables regulators until runtime use. Power-state sysfs resumes or suspends the chip. ALS reads wait for the first measurement after enable, then read raw registers and apply correction. Proximity enable updates reference counts and configures standalone mode, thresholds, LED current, and interrupt control. The threaded IRQ acknowledges status, handles fresh ALS data, notifies sysfs on threshold events, processes proximity interrupts, and schedules delayed work to synthesize no-proximity when hardware lacks a low-threshold interrupt.

## Dependencies
Uses Linux I2C SMBus APIs, regulators `Vcc`/`Vleds`, runtime/system PM, IRQ threading, sysfs attributes, delayed work, mutexes, wait queues, and `linux/platform_data/bh1770glc.h`.

## Integration Points
Board/platform data supplies glass attenuation, LED default current, and optional resource setup/release hooks. User space interacts entirely through sysfs attributes such as `lux0_input`, `prox0_raw`, thresholds, rates, calibration, `chip_id`, and `power_state`.

## Risks
The driver requires legacy platform data and has no OF/ACPI matching in this file. Many I2C writes in setup paths ignore intermediate errors. Proximity validity depends on ALS-based false-positive filtering and delayed-work timing. Runtime PM and sysfs calls share state through `chip->mutex`, but some simple setters update fields without always checking powered state until later hardware programming.

## Test/Build Signals
Build requires the I2C id table entries `bh1770glc` and `sfh7770`, platform data definitions, regulator support, and PM APIs. Runtime signals include successful chip detection, sysfs group creation, IRQ request, lux/proximity sysfs notifications, and PM suspend/resume behavior.
